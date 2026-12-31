
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Nouhaila ❤️</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 min-height:100vh;
 font-family:Georgia,serif;
 color:white;
 text-align:center;
 background:
 linear-gradient(rgba(20,0,20,.65),rgba(20,0,20,.8)),
 url("background.png") center/cover fixed;
 overflow-x:hidden;
}
.container{padding:35px 18px;max-width:650px;margin:auto}
h1{font-size:clamp(35px,9vw,55px);color:#ffb6d9}
h2{color:#ffd1e5}
p{line-height:1.8;font-size:17px}
.card{
 background:rgba(255,255,255,.12);
 border:1px solid rgba(255,255,255,.25);
 border-radius:20px;padding:22px;margin:20px 0;
 backdrop-filter:blur(8px);
}
button{
 background:#ff5c9b;color:white;border:0;
 border-radius:30px;padding:13px 22px;
 font-size:16px;margin:8px;cursor:pointer;
}
button:active{transform:scale(.96)}
#message,#secret{display:none}
.reasons{text-align:left;line-height:2}
.heart{
 position:fixed;bottom:-30px;
 animation:float 7s linear infinite;
 pointer-events:none;z-index:-1;
}
@keyframes float{
 to{transform:translateY(-110vh) rotate(360deg);opacity:0}
}
#timer{font-size:25px;color:#ffd1e5;font-weight:bold}
</style>
</head>

<body>
<div class="container">

<h1>Happy New Year 2027 ❤️</h1>
<h2>For my beautiful Nouhaila</h2>

<div class="card">
<p>
A new year is starting, and I just want you to know
that having you in my life makes everything more beautiful.
</p>
<p>You're my favorite person. ❤️</p>
</div>

<div class="card">
<h2>⏳ Countdown to 2027</h2>
<div id="timer">Loading...</div>
</div>

<div class="card">
<h2>💌 A letter for you</h2>
<p>There's something special waiting for you...</p>
<button onclick="openLetter()">Open your letter 💗</button>
<div id="message">
<p>
My dear Nouhaila,<br><br>
I hope this new year brings you happiness,
success, beautiful memories and endless smiles.
Thank you for being you.
I wish I could make every day as beautiful as you deserve.
<br><br>
Happy New Year, my special person. ❤️
</p>
</div>
</div>

<div class="card">
<h2>🌹 10 reasons you're special</h2>
<div class="reasons">
1. Your beautiful smile ❤️<br>
2. Your kind heart 💗<br>
3. The way you make me smile 😊<br>
4. Your beautiful personality 🌸<br>
5. Your laugh 🥹<br>
6. The happiness you bring ✨<br>
7. Your lovely soul 🦋<br>
8. The way you make ordinary moments special 💞<br>
9. Simply because you're YOU ❤️<br>
10. Because you're one of a kind 🌹
</div>
</div>

<div class="card">
<h2>🎁 One last surprise</h2>
<button onclick="surprise()">Click for your surprise 💝</button>
<div id="secret">
<h2>I'M SO LUCKY TO HAVE YOU ❤️</h2>
<p>May this year bring us even more beautiful memories together.</p>
<p>Forever special. 🌹</p>
</div>
</div>

<p style="margin-top:40px;color:#ffd1e5">
Made with love ❤️
</p>

</div>

<script>
function openLetter(){
 document.getElementById("message").style.display="block";
}
function surprise(){
 document.getElementById("secret").style.display="block";
}

function countdown(){
 const target=new Date("2027-01-01T00:00:00").getTime();
 const now=Date.now();
 const diff=target-now;
 const timer=document.getElementById("timer");

 if(diff<=0){
  timer.innerHTML="🎉 HAPPY NEW YEAR 2027 ❤️";
  return;
 }
 const d=Math.floor(diff/86400000);
 const h=Math.floor(diff%86400000/3600000);
 const m=Math.floor(diff%3600000/60000);
 const s=Math.floor(diff%60000/1000);
 timer.innerHTML=d+"d : "+h+"h : "+m+"m : "+s+"s";
}
countdown();
setInterval(countdown,1000);

const emojis=["❤️","💗","🌹","💕","✨"];
setInterval(()=>{
 const el=document.createElement("div");
 el.className="heart";
 el.innerHTML=emojis[Math.floor(Math.random()*emojis.length)];
 el.style.left=Math.random()*100+"vw";
 el.style.fontSize=(15+Math.random()*20)+"px";
 el.style.animationDuration=(5+Math.random()*5)+"s";
 document.body.appendChild(el);
 setTimeout(()=>el.remove(),10000);
},500);
</script>
</body>
</html>
