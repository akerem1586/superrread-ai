<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SuperRead</title>

<style>
body{
background:#000;
color:white;
font-family:Arial;
display:flex;
justify-content:center;
align-items:center;
height:100vh;
flex-direction:column;
margin:0;
}

#word{
font-size:48px;
font-weight:bold;
margin-bottom:40px;
}

button{
padding:15px 30px;
font-size:18px;
border:none;
border-radius:12px;
margin:10px;
background:#1e90ff;
color:white;
}

input{
width:300px;
}
</style>
</head>

<body>

<div id="word">Başla</div>

<input type="range" min="100" max="1000" value="300" id="speed">

<div>
<button onclick="startReading()">Başlat</button>
<button onclick="stopReading()">Dur</button>
</div>

<script>

let text =
"SuperRead hızlı okuma sistemi artık telefonda çalışıyor.";

let words = text.split(" ");

let index = 0;

let timer;

function startReading(){

let speed =
document.getElementById("speed").value;

let delay = 60000 / speed;

timer = setInterval(()=>{

if(index >= words.length){
clearInterval(timer);
return;
}

document.getElementById("word").innerText =
words[index];

index++;

}, delay);

}

function stopReading(){
clearInterval(timer);
}

</script>

</body>
</html>
