# my-quiz-game

<!DOCTYPE html>
<html lang="zh-TW">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>認識我的終極挑戰</title>
<style>
body{font-family:Arial,sans-serif;background:#101827;color:white;text-align:center;padding:20px}
main{max-width:480px;margin:auto;background:#1e293b;padding:22px;border-radius:20px}
h1{color:#facc15}
button,input{width:100%;padding:14px;margin:8px 0;border:0;border-radius:10px;font-size:17px;box-sizing:border-box}
button{background:#facc15;color:#111827;font-weight:bold}
.option{background:#334155;color:white;text-align:left}
.option:focus{outline:3px solid #facc15}
#result{font-size:24px;color:#4ade80}
</style>
</head>
<body>
<main>
<h1>🏆 認識我的終極挑戰</h1>
<p>8題挑戰・滿分100分</p>
<div id="start">
<input id="player" placeholder="輸入你的名字">
<button onclick="startGame()">開始遊戲</button>
</div>
<div id="game" hidden>
<h2 id="question"></h2>
<div id="options"></div>
<p id="progress"></p>
</div>
<div id="end" hidden>
<h2>🎉 挑戰完成！</h2>
<p id="result"></p>
<h3>🏆 排行榜</h3>
<div id="ranking"></div>
<button onclick="location.reload()">再玩一次</button>
</div>
</main>
<script>
const questions=[
["我喜歡的顏色？",["黑色","白色","藍色","紅色"],"黑色"],
["我最愛的運動？",["籃球","棒球","足球","排球"],"棒球"],
["我最喜歡的遊戲？",["Roblox","FREE FIRE","Minecraft","傳說對決"],"FREE FIRE"],
["我的生日？",["5月2日","2月5日","5月20日","12月5日"],"5月2日"],
["我最喜歡的球星？",["Kobe","CURRY","Jordan","LeBron"],"CURRY"],
["我的夢想？",["BMW M4","Benz","Porsche","法拉利"],"BMW M4"],
["我最常提起的歷史人物？",["秦始皇","孫中山","蔣介石","成吉思汗"],"蔣介石"],
["我是帥哥嗎？",["是","不是"],"是"]
];
let index=0,score=0,name="";
function startGame(){
name=document.getElementById("player").value.trim();
if(!name){alert("請輸入名字");return;}
document.getElementById("start").hidden=true;
document.getElementById("game").hidden=false;
showQuestion();
}
function showQuestion(){
let q=questions[index];
document.getElementById("question").textContent=(index+1)+". "+q[0];
document.getElementById("progress").textContent="第 "+(index+1)+" / 8 題";
let box=document.getElementById("options");
box.innerHTML="";
q[1].forEach(option=>{
let b=document.createElement("button");
b.className="option";
b.textContent=option;
b.onclick=()=>answer(option);
box.appendChild(b);
});
}
function answer(option){
if(option===questions[index][2])score+=12.5;
index++;
if(index<8)showQuestion();
else finish();
}
function finish(){
document.getElementById("game").hidden=true;
document.getElementById("end").hidden=false;
document.getElementById("result").textContent=name+"，你的分數："+score+"/100";
let list=JSON.parse(localStorage.getItem("quizRanking")||"[]");
list.push({name,score});
list.sort((a,b)=>b.score-a.score);
list=list.slice(0,20);
localStorage.setItem("quizRanking",JSON.stringify(list));
document.getElementById("ranking").innerHTML=list.map((p,i)=>
"<p>"+(i+1)+". "+escapeHTML(p.name)+" — "+p.score+"分</p>"
).join("");
}
function escapeHTML(s){
return s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}
</script>
</body>
</html>
