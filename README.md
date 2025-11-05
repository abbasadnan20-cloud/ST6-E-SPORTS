<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ST6 E-SPORTS</title>
<!-- React + ReactDOM + Babel CDN -->
<script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<style>
body { font-family: Arial, Helvetica, sans-serif; margin:0; padding:0; }
button { cursor:pointer; }
input, textarea, select { padding:4px; margin:2px 0; }
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel">

// --- START ST6 E-SPORTS APP ---
const STORAGE_KEY = 'st6_full_v1';
const defaultData = {
  site: { name: 'ST6 E-SPORTS', logo: null, description:'منصة بطولات وغرف تواصل' },
  users:[{id:'admin',username:'admin',pass:'admin',name:'Owner',role:'owner',bio:'Owner',avatar:null}],
  channels:[{id:'general',name:'General',description:'غرفة عامة',posts:[]}],
  games:[{id:'pubg',name:'PUBG'},{id:'csgo',name:'CS:GO'},{id:'bparty',name:'BML Party'}],
  tournaments:[],
  settings:{ ownerPayout:'' }
};

function loadData(){ const raw = localStorage.getItem(STORAGE_KEY); if(!raw){ localStorage.setItem(STORAGE_KEY,JSON.stringify(defaultData)); return defaultData;} try{ return JSON.parse(raw);}catch(e){localStorage.setItem(STORAGE_KEY,JSON.stringify(defaultData)); return defaultData;} }
function saveData(d){ localStorage.setItem(STORAGE_KEY,JSON.stringify(d)); }
function uid(prefix='id'){ return prefix+'_'+Math.random().toString(36).slice(2,9); }

function App(){
  const [data,setData] = React.useState(loadData());
  const [user,setUser] = React.useState(null);
  const [view,setView] = React.useState('home');
  const [selectedGame,setSelectedGame] = React.useState(data.games[0]?.id||null);
  const [auth,setAuth] = React.useState({username:'',pass:'',name:''});
  const [postText,setPostText] = React.useState('');

  React.useEffect(()=>{ saveData(data); },[data]);
  React.useEffect(()=>{ const last=localStorage.getItem('st6_last_user'); if(last){ const u = data.users.find(x=>x.username===last); if(u)setUser(u);} },[]);

  // --- Auth ---
  function register(){ const {username,pass,name} = auth; if(!username||!pass||!name)return alert('اكمل الحقول'); if(data.users.some(u=>u.username===username))return alert('اليوزر موجود'); const u={id:uid('u'),username,pass,name,role:'user',bio:'',avatar:null}; const nd={...data,users:[...data.users,u]}; setData(nd); setUser(u); localStorage.setItem('st6_last_user',username); setAuth({username:'',pass:'',name:''}); }
  function login(){ const {username,pass} = auth; const u=data.users.find(x=>x.username===username && x.pass===pass); if(!u)return alert('يوزر/باس خاطئ'); setUser(u); localStorage.setItem('st6_last_user',username); setAuth({username:'',pass:'',name:''}); }
  function logout(){ setUser(null); localStorage.removeItem('st6_last_user'); }

  // --- Site Settings ---
  function updateSite(changes){ if(!user||(user.role!=='owner'&&user.role!=='admin'))return alert('بس الادمن/الاونر'); const nd={...data,site:{...data.site,...changes}}; setData(nd); }
  function uploadLogo(file){ if(!file)return; const reader=new FileReader(); reader.onload=e=>updateSite({logo:e.target.result}); reader.readAsDataURL(file); }

  // --- Channels ---
  function createChannel(name,desc){ if(!user||(user.role!=='owner'&&user.role!=='admin'))return alert('بس الادمن/الاونر'); const ch={id:uid('ch'),name,description:desc||'',posts:[]}; setData({...data,channels:[...data.channels,ch]}); }
  function postToChannel(chId){ if(!user)return alert('سجل حتى تنشر'); if(!postText)return alert('اكتب شيء'); const post={id:uid('p'),authorId:user.id,text:postText,createdAt:Date.now()}; const nd={...data,channels:data.channels.map(c=>c.id===chId?{...c,posts:[post,...c.posts]}:c)}; setData(nd); setPostText(''); }

  // --- Profile ---
  function updateProfile(changes){ if(!user)return; const nd={...data,users:data.users.map(u=>u.id===user.id?{...u,...changes}:u)}; setData(nd); setUser({...user,...changes}); }
  function uploadAvatar(file){ if(!file)return; const reader=new FileReader(); reader.onload=e=>updateProfile({avatar:e.target.result}); reader.readAsDataURL(file); }

  // --- Games & Tournaments ---
  function createGame(name){ if(!user||(user.role!=='owner'&&user.role!=='admin'))return alert('بس الادمن/الاونر'); if(!name)return; const g={id:uid('g'),name}; setData({...data,games:[...data.games,g]}); }
  function createTournament({name,description,gameId,fee=0,capacity=16}){ if(!user||(user.role!=='owner'&&user.role!=='admin'))return alert('بس الادمن/الاونر'); if(!name||!gameId)return alert('ادخل اسم ولعبة'); const t={id:uid('t'),gameId,name,description,ownerId:user.id,fee:Number(fee)||0,capacity:Number(capacity)||16,entrants:[],results:null,createdAt:Date.now()}; setData({...data,tournaments:[...data.tournaments,t]}); }
  async function joinTournament(tId){ if(!user)return alert('سجل حتى تشترك'); const t=data.tournaments.find(x=>x.id===tId); if(!t)return alert('ماكو'); if(t.entrants.some(e=>e.userId===user.id))return alert('انته مسجل'); if(t.entrants.length>=t.capacity)return alert('امتلأت'); if(t.fee>0){ if(!window.confirm(`دفع ${t.fee} USD؟ (محاكاة)`))return; const res=await new Promise(r=>setTimeout(()=>r({success:true,txId:uid('tx')}),600)); if(!res.success)return alert('فشل الدفع'); const nd={...data,tournaments:data.tournaments.map(tt=>tt.id===tId?{...tt,entrants:[...tt.entrants,{userId:user.id,paidAt:Date.now(),txId:res.txId}]}:tt)}; setData(nd);}else{ const nd={...data,tournaments:data.tournaments.map(tt=>tt.id===tId?{...tt,entrants:[...tt.entrants,{userId:user.id,paidAt:null,txId:null}]}:tt)}; setData(nd);} }

  function runRoulette(tId,winnersCount=1){ if(!user||(user.role!=='owner'&&user.role!=='admin'))return alert('بس الادمن/الاونر'); const t=data.tournaments.find(x=>x.id===tId); if(!t)return alert('ماكو'); if(t.entrants.length===0)return alert('ماكو مشاركين'); const shuffled=t.entrants.map(e=>e.userId).sort(()=>Math.random()-0.5); const winners=shuffled.slice(0,winnersCount).map(id=>({userId:id,wonAt:Date.now()})); const nd={...data,tournaments:data.tournaments.map(tt=>tt.id===tId?{...tt,results:{winners,runAt:Date.now()}}:tt)}; setData(nd); }

  function withdrawTournamentFunds(tId){ if(!user||(user.role!=='owner'&&user.role!=='admin'))return alert('بس الادمن/الاونر'); const t=data.tournaments.find(x=>x.id===tId); if(!t)return alert('ماكو'); const total=t.entrants.length*(t.fee||0); if(total===0)return alert('ماكو فلوس'); alert(`محاكاة سحب ${total} USD الى ${data.settings.ownerPayout||'(لم يتم تحديده)'} - فعلياً استخدم مزود الدفع`); }

  function setAdmin(userId,makeAdmin=true){ if(!user||user.role!=='owner')return alert('بس الاونر'); const nd={...data,users:data.users.map(u=>u.id===userId?{...u,role:makeAdmin?'admin':'user'}:u)}; setData(nd); }

  const gamesList = data.games;
  const tournamentsForGame = gameId=>data.tournaments.filter(t=>t.gameId===gameId);

  // --- Render ---
  return (
    <div style={{display:'flex',height:'100vh'}}>
      <aside style={{width:300
