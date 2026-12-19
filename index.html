```html
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VOLLEYBALL RECEIVE</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;overflow:hidden;
 font-family:Arial,"Malgun Gothic",sans-serif;
 background:#152638;color:white;
 user-select:none;
}
#game{
 width:100%;height:100dvh;
 position:relative;overflow:hidden;
 background:linear-gradient(#79b5d7 0%,#c3dbe7 43%,#b5a17c 43%,#79694f 100%);
}
#scene{
 position:absolute;inset:0;width:100%;height:100%;
}
#hud{
 position:absolute;top:12px;left:12px;right:12px;
 display:flex;justify-content:space-between;
 gap:7px;z-index:5;pointer-events:none;
}
.stat{
 background:#12283deF;padding:8px 15px;
 border-radius:11px;min-width:72px;text-align:center;
 box-shadow:0 3px 9px #0002;
}
.stat small{display:block;font-size:10px;color:#a9c4d9}
.stat strong{font-size:20px}
#progress{
 position:absolute;top:75px;left:50%;
 transform:translateX(-50%);
 width:min(260px,65%);height:6px;
 background:#26394c;border-radius:10px;
 overflow:hidden;z-index:5;
}
#bar{height:100%;width:0;background:#39d9a2}
#message{
 position:absolute;top:18%;left:50%;
 transform:translateX(-50%);
 text-align:center;font-size:clamp(23px,5vw,38px);
 font-weight:900;text-shadow:0 3px 8px #0008;
 white-space:nowrap;z-index:4;
}
#submessage{
 font-size:13px;color:white;margin-top:7px;
}
#opponent{
 position:absolute;left:50%;top:23%;
 transform:translateX(-50%);
 width:45px;height:110px;z-index:2;
}
.head{
 position:absolute;left:13px;top:0;
 width:19px;height:19px;border-radius:50%;
 background:#e7b58e;
}
.body{
 position:absolute;left:8px;top:19px;
 width:30px;height:42px;border-radius:7px 7px 3px 3px;
 background:linear-gradient(90deg,#17435d,#327da0,#17435d);
}
.leg{
 position:absolute;top:57px;width:9px;height:44px;
 background:#344451;border-radius:5px;
 transform-origin:top;
}
.leg.l{left:12px}.leg.r{right:12px}
.sarm{
 position:absolute;top:25px;width:9px;height:43px;
 background:#e7b58e;border-radius:8px;
 transform-origin:top;
}
.sarm.l{left:6px;transform:rotate(35deg)}
.sarm.r{right:6px;transform:rotate(-35deg)}
#opponent.serving .sarm.r{
 animation:swing .65s ease-in-out infinite alternate;
}
#opponent.serving .sarm.l{
 animation:counter .65s ease-in-out infinite alternate;
}
#opponent.serving .body{
 animation:jump .65s ease-in-out infinite alternate;
}
@keyframes swing{
 from{transform:rotate(-55deg)}
 to{transform:rotate(100deg)}
}
@keyframes counter{
 from{transform:rotate(35deg)}
 to{transform:rotate(-20deg)}
}
@keyframes jump{
 from{transform:translateY(0)}
 to{transform:translateY(-10px)}
}
#ball{
 position:absolute;
 width:32px;height:32px;
 left:50%;top:35%;
 transform:translate(-50%,-50%);
 border-radius:50%;
 background:
 radial-gradient(circle at 30% 25%,#fff 0 9%,transparent 10%),
 conic-gradient(from 20deg,#f4e9c9 0deg 65deg,#e3a13b 65deg 130deg,#fff0c8 130deg 190deg,#e3a13b 190deg 260deg,#f7e7bd 260deg 360deg);
 box-shadow:inset -5px -5px 9px #794b1855,0 5px 12px #0006;
 z-index:4;display:none;
}
#ball:before{
 content:"";position:absolute;inset:3px;
 border:2px solid #b77925;
 border-radius:50%;
 transform:rotate(35deg) scaleX(.5);
}
#ball:after{
 content:"";position:absolute;inset:3px;
 border:2px solid #d29b43;
 border-radius:50%;
 transform:rotate(-35deg) scaleX(.5);
}
#ball.flying{
 animation:spin .24s linear infinite;
}
@keyframes spin{
 from{transform:translate(-50%,-50%) rotate(0deg)}
 to{transform:translate(-50%,-50%) rotate(360deg)}
}

/* 1인칭 양팔 */
#arms{
 position:absolute;
 bottom:-5%;left:50%;
 width:min(580px,100%);
 height:35%;
 transform:translateX(-50%);
 z-index:6;
 pointer-events:none;
 transition:transform .22s cubic-bezier(.2,.8,.3,1);
}
#arms.center{transform:translateX(-50%) rotate(0deg)}
#arms.left{transform:translateX(-50%) rotate(-17deg)}
#arms.right{transform:translateX(-50%) rotate(17deg)}
.forearm{
 position:absolute;bottom:0;
 width:49%;height:48%;
 border-radius:60px 60px 10px 10px;
 background:linear-gradient(90deg,#b87853,#edb58e 30%,#f4c6a1 65%,#bd805e);
 border:2px solid #a96f4d;
 box-shadow:inset 0 5px 10px #ffffff38,0 -3px 10px #0002;
}
#armL{left:0;transform:rotate(-26deg);transform-origin:bottom right}
#armR{right:0;transform:rotate(26deg);transform-origin:bottom left}
.hand{
 position:absolute;top:-20px;
 width:60px;height:45px;border-radius:20px;
 background:linear-gradient(140deg,#f1c39f,#c98c69);
 border:2px solid #a96f4d;
}
#armL .hand{right:0}
#armR .hand{left:0}
#arms.center .forearm{height:54%}
#arms.left .forearm,#arms.right .forearm{height:58%}
#arms.receiving{
 animation:impact .32s ease-out;
}
@keyframes impact{
 0%{transform:translateX(-50%) scale(1)}
 40%{transform:translateX(-50%) scale(1.08) translateY(-12px)}
 100%{transform:translateX(-50%) scale(1)}
}
#controls{
 position:absolute;bottom:12px;left:50%;
 transform:translateX(-50%);
 width:min(370px,94%);
 display:flex;gap:10px;z-index:8;
}
.key{
 flex:1;height:60px;
 background:#172f47ed;color:white;
 border:2px solid #ffffff55;
 border-radius:13px;
 font-size:24px;font-weight:bold;
 box-shadow:0 4px 0 #091522;
 cursor:pointer;
}
.key span{
 display:block;font-size:10px;
 color:#b8d0e5;margin-top:2px;
}
.key:active{
 transform:translateY(3px);
 background:#34739b;box-shadow:none;
}
#result{
 position:absolute;top:42%;left:50%;
 transform:translate(-50%,-50%);
 background:#112638ed;padding:15px 25px;
 border-radius:15px;font-size:27px;
 font-weight:900;z-index:9;
 display:none;text-align:center;
 white-space:nowrap;
}
#result small{
 display:block;font-size:12px;
 color:#c5d7e5;margin-top:5px;
}
#overlay{
 position:absolute;inset:0;
 background:#08121bdc;
 display:flex;justify-content:center;
 align-items:center;padding:15px;z-index:20;
}
.panel{
 width:min(420px,100%);
 background:#172b3d;padding:27px 22px;
 border-radius:20px;text-align:center;
 border:1px solid #456078;
 box-shadow:0 15px 50px #0008;
}
.panel h1{font-size:29px;margin:0 0 8px}
.panel p{color:#bdcddd;line-height:1.7;font-size:13px}
.start{
 width:100%;padding:15px;
 border:0;border-radius:12px;
 background:#28a6e0;color:white;
 font-weight:bold;font-size:17px;
 cursor:pointer;margin-top:12px;
}
@media(max-height:600px){
 #hud{top:5px}
 .stat{padding:5px 9px}
 #progress{top:58px}
 #message{top:15%}
 #opponent{top:20%;transform:translateX(-50%) scale(.8)}
 #arms{height:29%}
 #controls{bottom:5px}
 .key{height:48px}
}
</style>
</head>
<body>
<div id="game">
 <canvas id="scene"></canvas>

 <div id="hud">
  <div class="stat"><small>SCORE</small><strong id="score">0</strong></div>
  <div class="stat"><small>COMBO</small><strong id="combo">0</strong></div>
  <div class="stat"><small>ROUND</small><strong id="round">0</strong></div>
  <div class="stat"><small>SUCCESS</small><strong id="success">0</strong></div>
 </div>

 <div id="progress"><div id="bar"></div></div>

 <div id="message">
  READY?
  <div id="submessage">상대의 서브를 기다리세요!</div>
 </div>

 <div id="opponent">
  <div class="head"></div>
  <div class="body"></div>
  <div class="sarm l"></div>
  <div class="sarm r"></div>
  <div class="leg l"></div>
  <div class="leg r"></div>
 </div>

 <div id="ball"></div>

 <div id="arms" class="center">
  <div class="forearm" id="armL"><div class="hand"></div></div>
  <div class="forearm" id="armR"><div class="hand"></div></div>
 </div>

 <div id="result"></div>

 <div id="controls">
  <button class="key" onclick="move(1)">1<span>LEFT</span></button>
  <button class="key" onclick="move(2)">2<span>CENTER</span></button>
  <button class="key" onclick="move(3)">3<span>RIGHT</span></button>
 </div>

 <div id="overlay">
  <div class="panel">
   <h1>🏐 RECEIVE!</h1>
   <p>
    당신은 배구 경기의 리시버입니다.<br>
    상대 선수의 서브를 받아내세요!<br><br>
    <b>1 : 왼쪽으로 양팔 기울이기</b><br>
    <b>2 : 정면으로 양팔 모으기</b><br>
    <b>3 : 오른쪽으로 양팔 기울이기</b><br><br>
    공의 방향을 읽고 정확한 타이밍에 입력하세요.
   </p>
   <button class="start" onclick="startGame()">게임 시작</button>
  </div>
 </div>
</div>

<script>
const canvas=document.getElementById('scene');
const ctx=canvas.getContext('2d');
const ball=document.getElementById('ball');
const arms=document.getElementById('arms');
const opponent=document.getElementById('opponent');

let score=0,combo=0,round=0,success=0;
let active=false,playing=false;
let target=2,selected=0;
let progress=0,speed=0.75;
let lastTime=0;
let state='idle';
let receiveProgress=0;
let serveDelay=0;
let curve=0;
let startX=50,endX=50;
let ballY=0,ballX=50,ballSize=20;
let trail=[];

function resize(){
 const dpr=window.devicePixelRatio||1;
 canvas.width=innerWidth*dpr;
 canvas.height=innerHeight*dpr;
 canvas.style.width=innerWidth+'px';
 canvas.style.height=innerHeight+'px';
 ctx.setTransform(dpr,0,0,dpr,0,0);
 drawCourt();
}
window.addEventListener('resize',resize);

function drawCourt(){
 const w=innerWidth,h=innerHeight;
 ctx.clearRect(0,0,w,h);

 // 코트
 ctx.fillStyle='#b7a47c';
 ctx.fillRect(0,h*.43,w,h*.57);

 // 코트 원근
 ctx.strokeStyle='#ffffff9c';
 ctx.lineWidth=2;
 ctx.beginPath();
 ctx.moveTo(w*.12,h*.43);
 ctx.lineTo(w*.0,h);
 ctx.moveTo(w*.88,h*.43);
 ctx.lineTo(w,h);
 ctx.moveTo(w*.12,h*.43);
 ctx.lineTo(w*.88,h*.43);
 ctx.moveTo(0,h*.84);
 ctx.lineTo(w,h*.84);
 ctx.stroke();

 // 중앙 네트
 ctx.strokeStyle='#eeeeee';
 ctx.lineWidth=4;
 ctx.beginPath();
 ctx.moveTo(0,h*.43);
 ctx.lineTo(w,h*.43);
 ctx.stroke();

 ctx.strokeStyle='#ffffff80';
 ctx.lineWidth=1;
 for(let i=0;i<30;i++){
  let x=i*w/29;
  ctx.beginPath();
  ctx.moveTo(x,h*.43);
  ctx.lineTo(x,h*.49);
  ctx.stroke();
 }
 for(let i=1;i<5;i++){
  let y=h*(.43+i*.012);
  ctx.beginPath();
  ctx.moveTo(0,y);
  ctx.lineTo(w,y);
  ctx.stroke();
 }

 // 상대 선수들의 실루엣
 drawPlayer(w*.25,h*.30,.6);
 drawPlayer(w*.75,h*.30,.6);
 drawPlayer(w*.5,h*.23,.85);
}

function drawPlayer(x,y,s){
 ctx.save();
 ctx.translate(x,y);
 ctx.scale(s,s);
 ctx.fillStyle='#e5b58e';
 ctx.beginPath();
 ctx.arc(0,-17,9,0,Math.PI*2);
 ctx.fill();
 ctx.fillStyle='#24506c';
 ctx.fillRect(-11,-8,22,35);
 ctx.strokeStyle='#e5b58e';
 ctx.lineWidth=7;
 ctx.beginPath();
 ctx.moveTo(-9,0);ctx.lineTo(-19,17);
 ctx.moveTo(9,0);ctx.lineTo(19,17);
 ctx.stroke();
 ctx.strokeStyle='#303d48';
 ctx.lineWidth=7;
 ctx.beginPath();
 ctx.moveTo(-6,26);ctx.lineTo(-10,49);
 ctx.moveTo(6,26);ctx.lineTo(10,49);
 ctx.stroke();
 ctx.restore();
}

function updateUI(){
 document.getElementById('score').textContent=score;
 document.getElementById('combo').textContent=combo;
 document.getElementById('round').textContent=round;
 document.getElementById('success').textContent=success;
}

function startGame(){
 score=0;combo=0;round=0;success=0;
 active=true;
 document.getElementById('overlay').style.display='none';
 updateUI();
 nextServe();
}

function nextServe(){
 if(!active)return;
 state='serve';
 playing=true;
 selected=0;
 progress=0;
 receiveProgress=0;
 trail=[];
 target=Math.floor(Math.random()*3)+1;

 // 좌우 궤적 변화
 startX=50;
 endX=target===1?24:target===2?50:76;
 curve=(Math.random()-.5)*12;

 speed=.72+Math.min(round*.025,.28);

 ball.style.display='block';
 ball.classList.remove('flying');
 ball.style.width='20px';
 ball.style.height='20px';
 ball.style.left='50%';
 ball.style.top='32%';

 arms.className='center';
 opponent.classList.add('serving');

 document.getElementById('message').innerHTML=
 '상대가 서브합니다!';
 document.getElementById('bar').style.width='0%';
}

function move(n){
 if(!active)return;
 selected=n;
 arms.className=n===1?'left':n===2?'center':'right';
}

function showResult(hit,type){
 if(state==='result'||state==='receive')return;

 playing=false;
 state=hit?'receive':'result';
 progress=0;
 opponent.classList.remove('serving');

 const r=document.getElementById('result');
 r.style.display='block';

 if(hit){
  success++;
  combo++;
  score+=type==='PERFECT'?100:50;
  r.innerHTML=(type==='PERFECT'?'PERFECT! 🏐':'GOOD!')+
   '<small>리시브 성공! +'+(type==='PERFECT'?100:50)+'점</small>';

  arms.classList.add('receiving');
  document.getElementById('message').innerHTML='NICE RECEIVE!';
  ball.classList.remove('flying');
 }else{
  combo=0;
  r.innerHTML='MISS!'+
   '<small>공을 놓쳤습니다!</small>';
  document.getElementById('message').innerHTML='리시브 실패!';
  ball.style.display='none';
 }
 updateUI();
}

function endRound(){
 document.getElementById('result').style.display='none';
 arms.classList.remove('receiving');
 round++;
 updateUI();
 nextServe();
}

// 베지어 곡선으로 공의 비행 경로 표현
function getBallPosition(p){
 const x0=startX;
 const x1=endX;
 const cx=50+curve;
 const x=(1-p)*(1-p)*x0+
         2*(1-p)*p*cx+
         p*p*x1;

 const y=32+68*(p*p);
 return {x,y};
}

function animate(t){
 requestAnimationFrame(animate);

 let dt=Math.min((t-lastTime)/1000,.04);
 lastTime=t;

 if(!active)return;

 if(state==='serve'){
  progress+=dt*speed;
  let p=Math.min(progress,1);
  let pos=getBallPosition(p);

  ballX=pos.x;
  ballY=pos.y;
  ballSize=20+95*p;

  ball.style.left=ballX+'%';
  ball.style.top=ballY+'%';
  ball.style.width=ballSize+'px';
  ball.style.height=ballSize+'px';

  if(p>.10)ball.classList.add('flying');

  trail.push({x:ballX,y:ballY});
  if(trail.length>8)trail.shift();

  document.getElementById('bar').style.width=(p*100)+'%';

  if(p>.72){
   document.getElementById('message').innerHTML=
   '공이 다가옵니다!<div id="submessage">방향을 판단하세요!</div>';
  }

  if(p>=1){
   let hit=selected===target;
   let perfect=progress/speed>=.96&&progress/speed<=1.04;
   showResult(hit,perfect?'PERFECT':'GOOD');
  }
 }

 else if(state==='receive'){
  receiveProgress+=dt*2.1;
  let p=Math.min(receiveProgress,1);

  // 공이 리시브에 맞은 뒤 위로 튀어오름
  let startY=ballY;
  let bounceY=startY-40*p-30*Math.sin(p*Math.PI);
  let bounceX=ballX+(50-ballX)*p*.6;

  ball.style.display='block';
  ball.style.left=bounceX+'%';
  ball.style.top=bounceY+'%';
  ball.style.width=(ballSize*(1-.25*p))+'px';
  ball.style.height=(ballSize*(1-.25*p))+'px';

  if(p>=1){
   ball.style.display='none';
   setTimeout(endRound,250);
   state='waiting';
  }
 }
}
window.addEventListener('keydown',e=>{
 if(['1','2','3'].includes(e.key)){
  e.preventDefault();
  move(Number(e.key));
 }
});
resize();
requestAnimationFrame(animate);
</script>
</body>
</html>
```
