<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<title>Server Minecraft</title>

<style>
body{
    margin:0;
    font-family:Arial;
    background:#0f172a;
    color:white;
    text-align:center;
}

header{
    background:#22c55e;
    padding:30px;
}

.container{
    margin-top:50px;
}

.ip-box{
    background:#1e293b;
    display:inline-block;
    padding:20px;
    border-radius:10px;
    font-size:22px;
}

button{
    margin-top:20px;
    padding:12px 25px;
    font-size:18px;
    background:#22c55e;
    border:none;
    border-radius:6px;
    cursor:pointer;
}

button:hover{
    background:#16a34a;
}
</style>

</head>

<body>

<header>
<h1>Benvenuto nel nostro Server Minecraft</h1>
</header>

<div class="container">

<h2>IP del Server</h2>

<div class="ip-box">
116.202.218.205:3774
</div>

<br>

<button onclick="copyIP()">Copia IP</button>

<p style="margin-top:30px;">Versione: 1.20+</p>

</div>

<script>
function copyIP(){
navigator.clipboard.writeText("116.202.218.205:3774");
alert("IP copiato!");
}
</script>

</body>
</html>
