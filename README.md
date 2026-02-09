<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>San Valentín 💘</title>

<style>
body{
  font-family: Arial, sans-serif;
  background: linear-gradient(135deg,#ff9ad5,#ffe6f2);
  margin:0;
  min-height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  overflow:hidden;
}

/* Corazones */
.heart{
  position:fixed;
  top:-50px;
  font-size:24px;
  animation:fall linear infinite;
}

@keyframes fall{
  to{
    transform:translateY(110vh);
    opacity:0;
  }
}

.card{
  background:white;
  border-radius:24px;
  padding:28px;
  max-width:520px;
  width:94%;
  text-align:center;
  box-shadow:0 20px 40px rgba(0,0,0,.25);
  z-index:2;
}

h1{ color:#e60073; }

#emoji{ font-size:90px; margin:15px 0; }

#mensaje{ font-size:20px; margin-bottom:18px; }

button{
  padding:12px 20px;
  margin:6px;
  font-size:16px;
  border:none;
  border-radius:14px;
  background:#ff4da6;
  color:white;
  cursor:pointer;
}

button:hover{ background:#e60073; }

.flotar{
  animation:mover .3s infinite alternate;
}

@keyframes mover{
  from{transform:translateX(-5px);}
  to{transform:translateX(5px);}
}

#contador{
  margin-top:14px;
  font-size:18px;
  color:#b30059;
}
</style>
</head>

<body>

<audio id="music" loop>
  <source src="https://cdn.pixabay.com/audio/2022/03/15/audio_7c7b9a3bfa.mp3" type="audio/mpeg">
</audio>

<div class="card" id="card"></div>

<script>
const card = document.getElementById("card");
const music = document.getElementById("music");
let musicaIniciada = false;

/* Corazones */
function crearCorazon(){
  const heart = document.createElement("div");
  heart.className = "heart";
  heart.innerHTML = "💖";
  heart.style.left = Math.random()*100 + "vw";
  heart.style.animationDuration = (3 + Math.random()*3) + "s";
  document.body.appendChild(heart);
  setTimeout(()=>heart.remove(),6000);
}
setInterval(crearCorazon,400);

/* Música */
function playMusic(){
  if(!musicaIniciada){
    music.play();
    musicaIniciada = true;
  }
}

function inicio(){
  card.innerHTML = `
    <h1>🌷 Para la dueña de mi corazón 🌷</h1>
    <div id="emoji">🤔</div>
    <div id="mensaje">¿Estás libre este fin de semana? 😏💕</div>

    <button onclick="mal(this);playMusic()">No</button>
    <button onclick="meh(this);playMusic()">No sé</button>
    <button onclick="casi();playMusic()">Sí, pero solo para uno</button>

    <div id="contador"></div>
  `;
  iniciarContador();
}

function mal(btn){
  document.getElementById("emoji").innerHTML="😡";
  document.getElementById("mensaje").innerHTML=
  "Revisa bien que creo que no leíste bien el enunciado 😤";
  btn.classList.add("flotar");
}

function meh(btn){
  document.getElementById("emoji").innerHTML="😱";
  document.getElementById("mensaje").innerHTML=
  "¿CÓMO QUE NO SABES? 😱 Concéntrate mi amor.";
  btn.classList.add("flotar");
}

function casi(){
  card.innerHTML = `
    <h1>😏 Ajá…</h1>
    <div id="emoji">😏</div>
    <div id="mensaje">¿Quién es <b>UNO</b>? 😌</div>

    <button onclick="error()">Elías</button>
    <button onclick="error()">Mi bebé</button>
    <button onclick="bien()">Mi todo</button>
  `;
}

function error(){
  document.getElementById("emoji").innerHTML="😭";
  document.getElementById("mensaje").innerHTML=
  "Ups… revisa bien 🥺";
}

function bien(){
  card.innerHTML = `
    <h1>😍</h1>
    <div id="emoji">😍</div>
    <div id="mensaje">Entonces dime…<br><b>¿Quién es MI TODO?</b></div>

    <button onclick="final()">Tú</button>
    <button onclick="final()">Tú</button>
    <button onclick="final()">Tú</button>
  `;
}

function final(){
  card.innerHTML = `
    <h1>💖 ALISTA ESAS MALETAS 💖</h1>
    <div id="emoji">🥰</div>
    <div id="mensaje">
      🌄 NOS VAMOS A <b>BAÑOS DE AGUA SANTA</b> 🌄<br><br>
      San Valentín es nuestro 😌🌷
    </div>
  `;
}

function iniciarContador(){
  const fecha = new Date("Feb 14, 2026 00:00:00").getTime();
  setInterval(()=>{
    const ahora = new Date().getTime();
    const d = fecha - ahora;
    const dias = Math.floor(d/(1000*60*60*24));
    const c = document.getElementById("contador");
    if(c){
      c.innerHTML = `⏳ Faltan ${dias} días para San Valentín 💕`;
    }
  },1000);
}

inicio();
</script>

</body>
</html>
