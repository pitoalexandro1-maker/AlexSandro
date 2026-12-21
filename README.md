<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ALE WEBSITE</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:20px;background:#100d19;color:white;font-family:Arial,sans-serif}
body:after{content:"";position:fixed;inset:0;pointer-events:none;opacity:.07;z-index:5;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 180 180' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.8'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E")}
.app{max-width:850px;margin:auto}
header{display:flex;align-items:center;gap:12px;margin:10px 0 28px}
.logo{background:linear-gradient(135deg,#bd91ff,#7138cf);padding:15px;border-radius:15px;font-weight:bold;font-size:20px}
h1{font-size:19px;margin:0}
small,.muted{color:#aaa}
.hero,.card{background:#211a30;border:1px solid #ffffff12;border-radius:20px;padding:20px;margin-bottom:14px}
.hero{background:linear-gradient(135deg,#482875,#211831);animation:up .6s}
.hero h2{font-size:27px}
.big{font-size:32px;font-weight:bold;color:#c39aff}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.card{margin:0;animation:up .5s}
.card p{color:#aaa;font-size:12px}
.value{font-size:20px;font-weight:bold}
.green{color:#65e5a5}
.purple{color:#c39aff}
h3{margin:26px 0 14px}
.progress{height:9px;background:#ffffff20;border-radius:20px;overflow:hidden;margin:12px 0}
.progress div{height:100%;background:#a879ff;width:0%;transition:.5s}
input,select{width:100%;padding:14px;margin:8px 0 15px;background:#130f1e;color:white;border:1px solid #55436f;border-radius:12px}
button{width:100%;padding:15px;border:0;border-radius:12px;background:linear-gradient(120deg,#a77aff,#7043dc);color:white;font-weight:bold;font-size:15px}
.item{display:flex;justify-content:space-between;align-items:center;padding:13px 0;border-bottom:1px solid #ffffff15;font-size:13px;gap:8px}
.item small{display:block;margin-top:5px}
.delete{width:auto;padding:8px;background:#542b3d}
footer{text-align:center;color:#888;font-size:12px;margin:30px}
#toast{position:fixed;bottom:20px;left:50%;transform:translate(-50%,100px);background:#34234c;padding:14px;border-radius:12px;transition:.3s;z-index:10}
#toast.show{transform:translate(-50%,0)}
.skeleton{height:18px;background:linear-gradient(90deg,#211a30,#49385d,#211a30);background-size:200%;animation:shine 1s infinite;border-radius:8px}
@keyframes shine{to{background-position:-200%}}
@keyframes up{from{opacity:0;transform:translateY(15px)}to{opacity:1;transform:translateY(0)}}
@media(min-width:650px){body{padding:35px}.grid{grid-template-columns:repeat(4,1fr)}.hero{padding:30px}}
</style>
</head>
<body>
<div class="app" id="app">

<header>
<div class="logo">ALE</div>
<div><h1>ALE WEBSITE</h1><small>SMART MONEY MANAGEMENT</small></div>
</header>

<section class="hero">
<small>BUDGET BULANAN • 30 HARI</small>
<h2>Atur uangmu.<br>Atur masa depanmu.</h2>
<div class="big">Rp5.000.000</div>
<p class="muted">Rencanakan keuangan dengan bijak.</p>
</section>

<div class="grid">
<div class="card">
<p>💰 TOTAL BUDGET</p>
<div class="value purple">Rp5 Juta</div>
</div>
<div class="card">
<p>💸 TERPAKAI</p>
<div class="value" id="used">Rp0</div>
</div>
<div class="card">
<p>💵 SISA UANG</p>
<div class="value green" id="remaining">Rp5.000.000</div>
</div>
<div class="card">
<p>📅 BUDGET HARIAN</p>
<div class="value purple">Rp166.667</div>
</div>
</div>

<h3>📊 Kondisi keuangan</h3>
<div class="card">
<div class="item"><span>Penggunaan budget</span><b id="percent">0%</b></div>
<div class="progress"><div id="bar"></div></div>
<small id="message">Keuanganmu masih aman!</small>
</div>

<h3>📦 Pembagian kebutuhan</h3>
<div class="card" id="plans">
<div class="skeleton"></div>
</div>

<h3>➕ Catat pengeluaran</h3>
<div class="card">
<label>Nama pengeluaran</label>
<input id="name" placeholder="Contoh: Makan siang">

<label>Kategori</label>
<select id="category">
<option>Makan</option>
<option>Minum</option>
<option>Kos</option>
<option>Transportasi</option>
<option>Internet</option>
<option>Kebutuhan</option>
<option>Listrik</option>
<option>Kesehatan</option>
<option>Hiburan</option>
<option>Lainnya</option>
</select>

<label>Jumlah uang (Rupiah)</label>
<input id="amount" type="number" inputmode="numeric" placeholder="Contoh: 15000">

<button onclick="addExpense()">+ SIMPAN PENGELUARAN</button>
</div>

<h3>📝 Riwayat pengeluaran</h3>
<div class="card" id="history">
<small>Belum ada pengeluaran.</small>
</div>

<footer>
<b>ALE WEBSITE</b><br>
Kelola uang dengan bijak © 2026
</footer>
</div>

<div id="toast"></div>

<script>
const budget=5000000;

const plans=[
["Kos",1200000,"🏠"],
["Makan",1500000,"🍚"],
["Minum",250000,"🥤"],
["Transportasi",400000,"🛵"],
["Internet",150000,"📱"],
["Kebutuhan",300000,"🧼"],
["Listrik",200000,"💡"],
["Kesehatan",150000,"💊"],
["Hiburan",250000,"🎮"],
["Tabungan",500000,"🏦"],
["Dana darurat",100000,"🛡️"]
];

let expenses=[];
try{
expenses=JSON.parse(localStorage.getItem("aleData"))||[];
}catch(e){expenses=[]}

const rp=n=>"Rp"+Number(n).toLocaleString("id-ID");

function total(){
return expenses.reduce((s,e)=>s+e.amount,0);
}

function showToast(t){
let el=document.getElementById("toast");
el.textContent=t;
el.classList.add("show");
setTimeout(()=>el.classList.remove("show"),2200);
}

function safe(t){
return String(t).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}

function addExpense(){
let name=document.getElementById("name").value.trim();
let category=document.getElementById("category").value;
let amount=Number(document.getElementById("amount").value);

if(!name||!Number.isFinite(amount)||amount<=0){
showToast("Isi data dengan benar!");
return;
}
if(total()+amount>budget){
showToast("Budget Rp5 juta terlampaui!");
return;
}

expenses.push({id:Date.now(),name,category,amount});
localStorage.setItem("aleData",JSON.stringify(expenses));

document.getElementById("name").value="";
document.getElementById("amount").value="";
render();
showToast("Pengeluaran berhasil disimpan!");
}

function removeExpense(id){
expenses=expenses.filter(e=>e.id!==id);
localStorage.setItem("aleData",JSON.stringify(expenses));
render();
showToast("Data berhasil dihapus");
}

function render(){
let used=total();
let remaining=budget-used;
let pct=used/budget*100;

document.getElementById("used").textContent=rp(used);
document.getElementById("remaining").textContent=rp(remaining);
document.getElementById("remaining").style.color=remaining<500000?"#ff647c":"#65e5a5";
document.getElementById("percent").textContent=pct.toFixed(1)+"%";
document.getElementById("bar").style.width=Math.min(pct,100)+"%";

document.getElementById("message").textContent=
remaining<=0?"Budget habis!":
pct>=80?"⚠️ Hati-hati, uang hampir habis!":
pct>=50?"Tetap kendalikan pengeluaranmu.":
"✅ Keuanganmu masih aman!";

document.getElementById("plans").innerHTML=plans.map(p=>{
let usedCat=expenses.filter(e=>e.category===p[0]).reduce((s,e)=>s+e.amount,0);
let percent=usedCat/p[1]*100;
return `<div class="item">
<span>${p[2]} ${p[0]}<small>${rp(usedCat)} / ${rp(p[1])}</small></span>
<b>${rp(p[1])}</b>
</div>
<div class="progress"><div style="width:${Math.min(percent,100)}%;background:${percent>100?'#ff647c':'#a879ff'}"></div></div>`;
}).join("");

document.getElementById("history").innerHTML=expenses.length?
[...expenses].reverse().map(e=>
`<div class="item">
<span>${safe(e.name)}<small>${safe(e.category)}</small></span>
<span><b>${rp(e.amount)}</b><br><button class="delete" onclick="removeExpense(${e.id})">Hapus</button></span>
</div>`).join("")
:"<small>Belum ada pengeluaran.</small>";
}

setTimeout(()=>{
document.getElementById("app").style.opacity="1";
render();
},700);
</script>
</body>
</html>
