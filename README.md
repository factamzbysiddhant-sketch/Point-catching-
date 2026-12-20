# Point-catching

<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Catch The Ball PRO</title>
<style>
body{margin:0;background:#080d25;color:white;font-family:Arial;text-align:center}
h1{color:#67e8f9}
canvas{width:95%;max-width:400px;background:linear-gradient(#101c48,#263b73);border:3px solid #38bdf8;border-radius:15px;touch-action:none}
button{padding:13px 20px;margin:8px;border:0;border-radius:12px;background:#06b6d4;font-weight:bold;font-size:17px}
#screen{position:relative;margin:auto;width:95%;max-width:400px}
#startScreen{position:absolute;inset:0;background:#080d25dd;display:flex;flex-direction:column;align-items:center;justify-content:center;border-radius:15px}
#startScreen h2{color:#67e8f9;font-size:30px}
.info{display:flex;justify-content:space-around;gap:8px;padding:12px;flex-wrap:wrap}
</style>
</head>
<body>
<h1>🎮 CATCH THE BALL PRO</h1>
<div class="info">
<div>🏆 Score: <span id="score">0</span></div>
<div>🥇 Best: <span id="best">0</span></div>
<div>❤️ Lives: <span id="lives">3</span></div>
<div>🪙 Coins: <span id="coins">0</span></div>
</div>

<div id="screen">
<canvas id="game" width="360" height="500"></canvas>
<div id="startScreen">
<h2>🎮 CATCH THE BALL</h2>
<p>Are You Ready?</p>
<button onclick="startGame()">🚀 START GAME</button>
</div>
</div>

<p id="message">Catch the balls and collect coins!</p>
<button onclick="pauseGame()">⏸ PAUSE</button>
<button onclick="restartGame()">🔄 RESTART</button>
<button onclick="toggleSound()">🔊 SOUND ON</button>
<p>👆 Drag your finger to move the basket</p>

<script>
const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");
let score=0,coins=0,lives=3;
let best=Number(localStorage.getItem("catchBest")||0);
let running=false,paused=false,over=false;
let items=[],frame=0,speed=2.7,slowUntil=0,sound=true;
let basket={x:140,y:455,w:80,h:18};
document.getElementById("best").textContent=best;

function beep(f=500){
 if(!sound)return;
 try{
 let a=new(window.AudioContext||window.webkitAudioContext)();
 let o=a.createOscillator(),g=a.createGain();
 o.connect(g);g.connect(a.destination);
 o.frequency.value=f;g.gain.value=.05;
 o.start();o.stop(a.currentTime+.08);
 o.onended=()=>a.close();
 }catch(e){}
}
function ui(){
 scoreEl.textContent=score;
 coinsEl.textContent=coins;
 livesEl.textContent=lives;
 bestEl.textContent=best;
}
const scoreEl=document.getElementById("score");
const coinsEl=document.getElementById("coins");
const livesEl=document.getElementById("lives");
const bestEl=document.getElementById("best");

function startGame(){
 if(running)return;
 if(over){restartGame();return;}
 running=true;paused=false;
 document.getElementById("startScreen").style.display="none";
 document.getElementById("message").textContent="Good luck! 🎯";
 beep(600);
}
function pauseGame(){
 if(!running)return;
 paused=!paused;
 document.getElementById("message").textContent=paused?"PAUSED":"Keep Playing!";
}
function restartGame(){
 score=0;coins=0;lives=3;speed=2.7;
 items=[];frame=0;over=false;paused=false;running=true;
 basket.x=140;ui();
 document.getElementById("startScreen").style.display="none";
 document.getElementById("message").textContent="Game Started!";
}
function toggleSound(){
 sound=!sound;
 document.querySelectorAll("button")[3].textContent=sound?"🔊 SOUND ON":"🔇 SOUND OFF";
}
function spawn(){
 let r=Math.random();
 let type=r<.55?"ball":r<.78?"coin":r<.9?"star":"slow";
 items.push({x:20+Math.random()*320,y:-20,type,r:14,vy:speed+Math.random()});
}
function finish(){
 running=false;over=true;
 best=Math.max(best,score);
 localStorage.setItem("catchBest",best);ui();
 document.getElementById("message").textContent="GAME OVER! Score: "+score;
 document.getElementById("startScreen").style.display="flex";
 document.querySelector("#startScreen h2").textContent="GAME OVER!";
 document.querySelector("#startScreen p").textContent="Your Score: "+score;
 document.querySelector("#startScreen button").textContent="🔄 PLAY AGAIN";
}
function draw(){
 ctx.clearRect(0,0,360,500);
 for(let i=0;i<25;i++){
 ctx.fillStyle="#ffffff55";ctx.fillRect(i*73%360,i*113%500,2,2);
 }
 ctx.shadowColor="#38bdf8";ctx.shadowBlur=15;
 ctx.fillStyle="#38bdf8";
 ctx.beginPath();ctx.roundRect(basket.x,basket.y,basket.w,basket.h,7);ctx.fill();
 ctx.shadowBlur=0;
 items.forEach(o=>{
 let c={ball:"#fb4242",coin:"#facc15",star:"#e879f9",slow:"#38bdf8"}[o.type];
 ctx.beginPath();ctx.arc(o.x,o.y,o.r,0,Math.PI*2);
 ctx.fillStyle=c;ctx.fill();
 ctx.fillStyle="white";ctx.font="15px Arial";ctx.textAlign="center";
 ctx.fillText({ball:"●",coin:"$",star:"★",slow:"❄"}[o.type],o.x,o.y+5);
 });
 if(paused){
 ctx.fillStyle="#000a";ctx.fillRect(0,0,360,500);
 ctx.fillStyle="white";ctx.font="bold 32px Arial";
 ctx.textAlign="center";ctx.fillText("PAUSED",180,250);
 }
}
function update(){
 if(running&&!paused&&!over){
 frame++;
 if(frame%48===0)spawn();
 speed=Math.min(7,speed+.0008);
 items.forEach((o,i)=>{
 o.y+=o.vy*(Date.now()<slowUntil?.5:1);
 if(o.y+o.r>=basket.y&&o.y-o.r<=basket.y+basket.h&&o.x>=basket.x-8&&o.x<=basket.x+basket.w+8){
 if(o.type==="ball"){score+=10;beep(650);}
 if(o.type==="coin"){coins++;score+=5;beep(900);}
 if(o.type==="star"){score+=30;beep(1000);}
 if(o.type==="slow"){slowUntil=Date.now()+5000;beep(400);}
 items.splice(i,1);ui();
 }else if(o.y>510){
 if(o.type==="ball"){lives--;ui();beep(180);if(lives<=0)finish();}
 items.splice(i,1);
 }
 });
 }
 draw();
 requestAnimationFrame(update);
}
function move(e){
 let r=canvas.getBoundingClientRect();
 basket.x=Math.max(0,Math.min(280,(e.clientX-r.left)*360/r.width-40));
}
canvas.addEventListener("pointerdown",e=>{canvas.setPointerCapture(e.pointerId);move(e);});
canvas.addEventListener("pointermove",e=>{if(e.buttons||e.pointerType==="touch")move(e);});
ui();update();
</script>
</body>
</html>
