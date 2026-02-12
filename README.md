<!DOCTYPE html>
<html>
<head>
<title>Night Game</title>
</head>

<body style="background:#0d0d0d;color:white;font-family:sans-serif;text-align:center">

<h1>🌙 Night Game</h1>

<div style="margin-top:30px">
<input id="name" placeholder="Enter name" style="padding:10px;font-size:16px">
<button onclick="join()" style="padding:10px 20px;font-size:16px">Join Room</button>
</div>

<h3>Players:</h3>
<div id="players"></div>

<div style="margin-top:30px">
<input id="msg" placeholder="Type message" style="padding:10px;font-size:16px">
<button onclick="send()" style="padding:10px 20px;font-size:16px">Send</button>
</div>

<div id="chat" style="margin-top:20px"></div>

<script>
let players=[]

function join(){
let n=document.getElementById("name").value
if(n==="") return
players.push(n)
document.getElementById("players").innerHTML=players.join("<br>")
}

function send(){
let m=document.getElementById("msg").value
if(m==="") return
document.getElementById("chat").innerHTML+="<p>"+m+"</p>"
}
</script>

</body>
</html>
