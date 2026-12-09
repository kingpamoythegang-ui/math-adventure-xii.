# Petualangan Matwa

<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Math Adventure XII</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#101b2b;
 color:white;
 font-family:Arial,sans-serif;
 text-align:center;
}
h1{color:#ffd166}
.container{
 max-width:750px;
 margin:auto;
 padding:15px;
}
.panel{
 background:#203653;
 border-radius:15px;
 padding:15px;
 margin-bottom:15px;
}
canvas{
 width:100%;
 max-width:640px;
 background:#426d43;
 border:4px solid #d6a85c;
 border-radius:8px;
 image-rendering:pixelated;
}
button{
 border:0;
 border-radius:9px;
 padding:13px 18px;
 margin:4px;
 background:#3284e8;
 color:white;
 font-size:16px;
 cursor:pointer;
}
button:active{background:#174c9c}
#controls{
 display:grid;
 grid-template-columns:repeat(3,60px);
 justify-content:center;
 gap:5px;
 margin-top:10px;
}
#controls button{height:52px;font-size:22px}
#questionBox{
 display:none;
 position:fixed;
 inset:0;
 background:#000c;
 align-items:center;
 justify-content:center;
 padding:15px;
}
#questionPanel{
 width:100%;
 max-width:430px;
 background:#203653;
 padding:25px;
 border-radius:18px;
}
.option{
 display:block;
 width:100%;
 margin:9px 0;
}
#message{color:#ffd166;min-height:25px}
</style>
</head>

<body>
<div class="container">

<h1>⚔️ MATH ADVENTURE XII</h1>
<p>Petualangan Mencari Harta Karun</p>

<div class="panel">
 <div id="stats">
 ❤️ Nyawa: <b id="hp">3</b> |
 ⭐ Skor: <b id="score">0</b> |
 🔑 Kunci: <b id="key">0</b>
 </div>
</div>

<div class="panel" id="start">
 <h2>🌍 Dunia Petualangan</h2>
 <p>Jelajahi dunia, kalahkan musuh, dan pecahkan teka-teki matematika!</p>
 <button onclick="start()">MULAI PETUALANGAN</button>
</div>

<div class="panel" id="world" style="display:none">
 <h3 id="location">🌳 Hutan Misterius</h3>
 <canvas id="game" width="640" height="400"></canvas>

 <p id="message">Gunakan tombol untuk bergerak!</p>

 <div id="controls">
  <span></span>
  <button onclick="move(0,-1)">⬆️</button>
  <span></span>
  <button onclick="move(-1,0)">⬅️</button>
  <button onclick="interact()">⚔️</button>
  <button onclick="move(1,0)">➡️</button>
  <span></span>
  <button onclick="move(0,1)">⬇️</button>
  <span></span>
 </div>
 <p>PC: gunakan tombol WASD atau panah keyboard.</p>
</div>

<div class="panel" id="end" style="display:none">
 <h2 id="endTitle">🏆 Petualangan Selesai!</h2>
 <h3 id="finalScore"></h3>
 <button onclick="location.reload()">MAIN LAGI</button>
</div>

</div>

<div id="questionBox">
 <div id="questionPanel">
  <h2>📜 Tantangan Matematika</h2>
  <p id="question"></p>
  <div id="options"></div>
  <p id="answerMessage"></p>
 </div>
</div>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

let player={x:60,y:60};
let hp=3,score=0,keys=0;
let level=0;
let enemy={x:460,y:250};
let done=[];
let activeQuestion=false;

const worlds=[
 {name:"🌳 Hutan Limit",color:"#397b45",x:520,y:300},
 {name:"⛰️ Gunung Turunan",color:"#657b9a",x:500,y:70},
 {name:"🕳️ Gua Integral",color:"#57466d",x:90,y:300},
 {name:"🏰 Kastil Trigonometri",color:"#8c624a",x:520,y:180},
 {name:"💎 Istana Harta Karun",color:"#8d7136",x:320,y:200}
];

const questions=[
 [
  ["Limit (x²-4)/(x-2), x→2 adalah?",["2","4","6","8"],1],
  ["Limit (x²-9)/(x-3), x→3 adalah?",["3","6","9","12"],1],
  ["Limit (2x+4), x→3 adalah?",["8","9","10","12"],2]
 ],
 [
  ["Turunan x² adalah?",["x","2x","x³","2"],1],
  ["Turunan 3x³ adalah?",["3x²","6x","9x²","9x³"],2],
  ["Turunan 5x+7 adalah?",["5","7","5x","0"],0]
 ],
 [
  ["Integral 2x dx adalah?",["x²+C","2x²+C","x+C","2+C"],0],
  ["Integral 3x² dx adalah?",["3x³+C","x³+C","6x+C","x²+C"],1],
  ["Integral 4 dx adalah?",["4x+C","x⁴+C","4+C","2x+C"],0]
 ],
 [
  ["Sin 30° adalah?",["1","1/2","√3/2","0"],1],
  ["Cos 60° adalah?",["1","0","1/2","√3/2"],2],
  ["Tan 45° adalah?",["0","1","2","√3"],1]
 ],
 [
  ["Sin 90° adalah?",["0","1/2","1","√3/2"],2],
  ["Turunan x³ adalah?",["x²","2x","3x²","3x"],2],
  ["Integral 6x dx adalah?",["3x²+C","6x²+C","x²+C","6+C"],0]
 ]
];

function start(){
 document.getElementById("start").style.display="none";
 document.getElementById("world").style.display="block";
 draw();
}

function draw(){
 ctx.fillStyle=worlds[level].color;
 ctx.fillRect(0,0,640,400);

 // Rumput dan jalan
 for(let i=0;i<35;i++){
  ctx.fillStyle=i%2?"#ffffff15":"#00000012";
  ctx.fillRect((i*83)%640,(i*47)%400,12,12);
 }

 ctx.fillStyle="#b98b52";
 ctx.fillRect(270,0,90,400);
 ctx.fillRect(0,160,640,75);

 // Pohon
 for(let i=0;i<8;i++){
  let x=(i*91+40)%600;
  let y=(i*57+20)%350;
  ctx.font="30px Arial";
  ctx.fillText("🌳",x,y+25);
 }

 // Musuh
 if(!done[level]){
  ctx.font="35px Arial";
  ctx.fillText("👾",enemy.x,enemy.y);
 }

 // Harta
 ctx.font="35px Arial";
 ctx.fillText("💎",worlds[level].x,worlds[level].y);

 // Pemain
 ctx.font="36px Arial";
 ctx.fillText("🧙",player.x,player.y);

 document.getElementById("location").innerText=worlds[level].name;
}

function move(dx,dy){
 if(activeQuestion)return;

 player.x=Math.max(20,Math.min(600,player.x+dx*20));
 player.y=Math.max(35,Math.min(370,player.y+dy*20));

 if(!done[level] &&
 Math.hypot(player.x-enemy.x,player.y-enemy.y)<48){
  askQuestion();
 }

 if(done[level] &&
 Math.hypot(player.x-worlds[level].x,
 player.y-worlds[level].y)<55){
  finishLevel();
 }

 draw();
}

function interact(){
 if(!done[level] &&
 Math.hypot(player.x-enemy.x,player.y-enemy.y)<70){
  askQuestion();
 }else if(done[level]){
  finishLevel();
 }else{
  document.getElementById("message").innerText=
  "Dekati musuh untuk memulai tantangan!";
 }
}

function askQuestion(){
 if(activeQuestion)return;
 activeQuestion=true;

 let q=questions[level][Math.floor(Math.random()*3)];
 document.getElementById("question").innerText=q[0];

 let area=document.getElementById("options");
 area.innerHTML="";

 q[1].forEach((a,i)=>{
  let btn=document.createElement("button");
  btn.className="option";
  btn.innerText=String.fromCharCode(65+i)+". "+a;
  btn.onclick=()=>answer(i,q[2]);
  area.appendChild(btn);
 });

 document.getElementById("answerMessage").innerText="";
 document.getElementById("questionBox").style.display="flex";
}

function answer(i,correct){
 if(i===correct){
  score+=100;
  document.getElementById("answerMessage").innerText=
  "✅ BENAR! Musuh berhasil dikalahkan!";
  done[level]=true;
  keys++;
 }else{
  hp--;
  document.getElementById("answerMessage").innerText=
  "❌ Salah! Jawaban yang benar: "+
  String.fromCharCode(65+correct);
 }

 update();

 setTimeout(()=>{
  document.getElementById("questionBox").style.display="none";
  activeQuestion=false;

  if(hp<=0){
   gameOver();
   return;
  }

  if(done[level]){
   document.getElementById("message").innerText=
   "Musuh kalah! Cari kristal 💎 untuk melanjutkan.";
  }else{
   document.getElementById("message").innerText=
   "Coba lagi! Dekati musuh.";
  }

  draw();
 },1200);
}

function finishLevel(){
 if(!done[level])return;

 if(level===4){
  gameOver(true);
  return;
 }

 level++;
 player.x=60;
 player.y=60;
 enemy.x=460;
 enemy.y=250;

 document.getElementById("message").innerText=
 "Wilayah baru terbuka!";
 draw();
}

function update(){
 document.getElementById("hp").innerText=hp;
 document.getElementById("score").innerText=score;
 document.getElementById("key").innerText=keys;
}

function gameOver(win=false){
 document.getElementById("world").style.display="none";
 document.getElementById("end").style.display="block";

 document.getElementById("endTitle").innerText=
 win?"🏆 KAMU MENEMUKAN HARTA KARUN!":"💀 PETUALANGAN BERAKHIR";

 document.getElementById("finalScore").innerText=
 "Skor akhir: "+score+" | Kunci: "+keys;
}

document.addEventListener("keydown",e=>{
 const k=e.key.toLowerCase();
 if(k==="arrowup"||k==="w")move(0,-1);
 if(k==="arrowdown"||k==="s")move(0,1);
 if(k==="arrowleft"||k==="a")move(-1,0);
 if(k==="arrowright"||k==="d")move(1,0);
 if(k===" "||k==="enter")interact();
});
</script>
</body>
</html>

