<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<title>Minecraft Server</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>

body{
margin:0;
font-family:'Poppins',sans-serif;
background:#0f172a;
color:white;
}

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 10%;
background:#020617;
}

.logo{
font-size:28px;
font-weight:700;
color:#22c55e;
}

.hero{
text-align:center;
padding:120px 20px;
background:linear-gradient(135deg,#020617,#0f172a);
}

.hero h1{
font-size:50px;
margin-bottom:10px;
}

.hero p{
color:#94a3b8;
}

.ip-box{
margin-top:30px;
display:inline-block;
background:#1e293b;
padding:20px 40px;
border-radius:10px;
font-size:24px;
}

button{
margin-top:20px;
padding:14px 30px;
font-size:18px;
background:#22c55e;
border:none;
border-radius:8px;
cursor:pointer;
}

button:hover{
background:#16a34a;
}

.status{
margin-top:60px;
text-align:center;
}

.card{
display:inline-block;
background:#1e293b;
padding:25px;
margin:10px;
border-radius:10px;
width:200px;
}

footer{
margin-top:80px;
padding:30px;
text-align:center;
background:#020617;
color:#94a3b8;
}

</style>
</head>

<body>

<header>
<div class="logo">MyMC Server</div>
</header>

<section class="hero">

<h1>Benvenuto nel nostro server</h1>
<p>Unisciti alla nostra community Minecraft</p>

<div class="ip-box">
116.202.218.205:3774
</div>

<br>

<button onclick="copyIP()">Copia IP</button>

</section>

<section class="status">

<div class="card">
<h2>Server</h2>
<p id="status">Controllo...</p>
</div>

<div class="card">
<h2>Giocatori</h2>
<p id="players">0</p>
</div>

</section>

<footer>
© 2026 Minecraft Server
</footer>

<script>

function copyIP(){
navigator.clipboard.writeText("116.202.218.205:3774");
alert("IP copiato!");
}

fetch("https://api.mcsrvstat.us/2/116.202.218.205:3774")
.then(res=>res.json())
.then(data=>{
if(data.online){
document.getElementById("status").innerHTML="🟢 Online";
document.getElementById("players").innerHTML=data.players.online + "/" + data.players.max;
}else{
document.getElementById("status").innerHTML="🔴 Offline";
}
});

</script>

</body>
</html>
