<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>For My Love ❤️</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
}

html{
scroll-behavior:smooth;
}

body{

background:linear-gradient(135deg,#FFEAF4,#FFD6E7,#FFC6DA,#FFB8D0,#FFEAF4);

overflow-x:hidden;

color:white;

}

/* Scrollbar */

::-webkit-scrollbar{
width:10px;
}

::-webkit-scrollbar-thumb{
background:#ff6fa8;
border-radius:20px;
}

::-webkit-scrollbar-track{
background:#ffe8f1;
}

/* PASSWORD SCREEN */

#passwordScreen{

position:fixed;

top:0;

left:0;

width:100%;

height:100%;

display:flex;

justify-content:center;

align-items:center;

background:linear-gradient(135deg,#FFEAF4,#FFD6E7,#FFC6DA);

z-index:999999;

transition:1s;

}

.passwordBox{

width:360px;

padding:40px;

border-radius:25px;

background:rgba(255,255,255,.18);

backdrop-filter:blur(20px);

border:1px solid rgba(255,255,255,.35);

box-shadow:0 20px 50px rgba(255,105,180,.25);

text-align:center;

}

.passwordBox h1{

font-size:34px;

margin-bottom:15px;

}

.passwordBox p{

margin-bottom:20px;

}

.passwordBox input{

width:100%;

padding:15px;

border:none;

outline:none;

border-radius:15px;

font-size:18px;

margin-bottom:20px;

}

.passwordBox button{

width:100%;

}

/* Floating Hearts */

.hearts{

position:fixed;

top:0;

left:0;

width:100%;

height:100%;

pointer-events:none;

overflow:hidden;

z-index:1;

}

.hearts span{

position:absolute;

bottom:-100px;

font-size:24px;

animation:float 12s linear infinite;

opacity:.8;

}

.hearts span:nth-child(1){left:5%;animation-delay:0s;}
.hearts span:nth-child(2){left:15%;animation-delay:2s;}
.hearts span:nth-child(3){left:25%;animation-delay:5s;}
.hearts span:nth-child(4){left:35%;animation-delay:1s;}
.hearts span:nth-child(5){left:45%;animation-delay:6s;}
.hearts span:nth-child(6){left:55%;animation-delay:3s;}
.hearts span:nth-child(7){left:65%;animation-delay:7s;}
.hearts span:nth-child(8){left:75%;animation-delay:4s;}
.hearts span:nth-child(9){left:85%;animation-delay:8s;}
.hearts span:nth-child(10){left:95%;animation-delay:9s;}

@keyframes float{

0%{

transform:translateY(0) rotate(0deg);

opacity:0;

}

20%{

opacity:1;

}

100%{

transform:translateY(-120vh) rotate(360deg);

opacity:0;

}

}

/* HERO */

.hero{

height:100vh;

display:flex;

justify-content:center;

align-items:center;

text-align:center;

padding:20px;

position:relative;

z-index:5;

}

.hero-content{

max-width:850px;

animation:fadeIn 2s;

}

.hero h1{

font-size:68px;

margin-bottom:20px;

text-shadow:0 10px 30px rgba(255,105,180,.3);

}

.hero p{

font-size:22px;

line-height:1.8;

margin-bottom:40px;

}

button{

padding:18px 45px;

border:none;

border-radius:50px;

background:white;

color:#ff4f87;

font-size:20px;

font-weight:bold;

cursor:pointer;

transition:.4s;

}

button:hover{

transform:scale(1.08);

}

@keyframes fadeIn{

from{

opacity:0;

transform:translateY(60px);

}

to{

opacity:1;

transform:translateY(0);

}

}

/* Sections */

section{

padding:100px 9%;

position:relative;

z-index:5;

}

.title{

font-size:52px;

text-align:center;

margin-bottom:60px;

}

/* Glass Cards */

.cards{

display:grid;

grid-template-columns:repeat(auto-fit,minmax(260px,1fr));

gap:30px;

}

.card{

background:rgba(255,255,255,.18);

backdrop-filter:blur(18px);

border:1px solid rgba(255,255,255,.35);

padding:35px;

border-radius:25px;

transition:.4s;

box-shadow:0 20px 40px rgba(255,105,180,.15);

}

.card:hover{

transform:translateY(-10px);

}

.card h2{

margin-bottom:15px;

}

.card p{
/* Timeline */

.timeline{
position:relative;
max-width:900px;
margin:auto;
}

.timeline::after{
content:'';
position:absolute;
width:6px;
background:white;
top:0;
bottom:0;
left:50%;
margin-left:-3px;
}

.container{
padding:20px 40px;
position:relative;
width:50%;
}

.left{
left:0;
}

.right{
left:50%;
}

.content{
background:rgba(255,255,255,.18);
backdrop-filter:blur(20px);
border:1px solid rgba(255,255,255,.35);
padding:25px;
border-radius:20px;
box-shadow:0 15px 35px rgba(255,105,180,.15);
}

.container::after{
content:"💖";
position:absolute;
right:-18px;
top:25px;
font-size:24px;
}

.right::after{
left:-18px;
}

/* Letter */

.letter{

background:rgba(255,255,255,.18);

backdrop-filter:blur(20px);

border:1px solid rgba(255,255,255,.35);

padding:45px;

border-radius:25px;

font-size:20px;

line-height:2;

box-shadow:0 15px 35px rgba(255,105,180,.15);

}

/* Responsive */

@media(max-width:900px){

.hero h1{
font-size:46px;
}

.hero p{
font-size:18px;
}

.title{
font-size:36px;
}

.timeline::after{
left:20px;
}

.container{
width:100%;
padding-left:60px;
padding-right:20px;
}

.left,
.right{
left:0;
}

.container::after{
left:8px;
}

.passwordBox{
width:90%;
padding:30px;
}

button{
width:100%;
max-width:320px;
}

}

</style>

</head>

<body>

<div id="passwordScreen">

<div class="passwordBox">

<h1>💖 Private Website 💖</h1>

<p>Enter Password</p>

<input
type="password"
id="password"
placeholder="Password">

<button onclick="checkPassword()">

Open My Heart ❤️

</button>

<p id="wrong" style="margin-top:15px;color:#fff59d;"></p>

</div>

</div>

<div class="hearts">

<span>💖</span>
<span>💕</span>
<span>💗</span>
<span>💞</span>
<span>❤️</span>
<span>💓</span>
<span>💘</span>
<span>💝</span>
<span>🌸</span>
<span>💖</span>

</div>

<section class="hero">

<div class="hero-content">

<h1>I'm Truly Sorry ❤️</h1>

<p>

Every word on this page comes straight from my heart.

I know I made mistakes.

I know I hurt you.

This isn't just a website...

It's my sincere apology.

</p>

<button onclick="document.getElementById('journey').scrollIntoView({behavior:'smooth'})">

Read My Heart 💌

</button>

</div>

</section> 
<section id="journey">

<h1 class="title">

Our Beautiful Journey ❤️

</h1>

<div class="timeline">

<div class="container left">

<div class="content">

<h2>🌸 Where It All Began</h2>

<p>

The day you entered my life,
everything slowly started changing.
You became my happiness,
my comfort,
my safe place.

</p>

</div>

</div>

<div class="container right">

<div class="content">

<h2>💕 Falling In Love</h2>

<p>

Every conversation...
Every smile...
Every late-night chat...
became memories I'll never forget.

</p>

</div>

</div>

<div class="container left">

<div class="content">

<h2>❤️ Our 4.5 Years</h2>

<p>

These years were full of love,
laughter,
little fights,
countless memories,
and beautiful moments.

Every second with you was precious.

</p>

</div>

</div>

<div class="container right">

<div class="content">

<h2>💔 My Mistake</h2>

<p>

I know I hurt you.

I know I disappointed you.

I can't change what happened,

but I promise to become someone

who never hurts your heart again.

</p>

</div>

</div>

</div>

</section>

<section>

<h1 class="title">

A Letter From My Heart 💌

</h1>

<div class="letter">

<p>

My Love,

<br><br>

I'm not here to make excuses.

I'm here because I genuinely want to say...

I'm sorry.

<br><br>

You have always been one of the most beautiful parts of my life.

Thank you for every smile.

Thank you for every call.

Thank you for every memory.

Thank you for loving me even when I wasn't perfect.

<br><br>

I know I made mistakes.

Some mistakes broke your trust.

Some hurt your heart.

For that,

I'm deeply sorry.

<br><br>

If I could go back,

I'd protect every smile of yours.

I'd never let tears come into your eyes because of me.

<br><br>

You deserve love.

You deserve respect.

You deserve honesty.

And I promise I'll keep becoming a better person,

not only for us,

but because you deserve the very best.

<br><br>

No matter what happens in life,

I'll always respect you,

care for you,

and be thankful that I got the chance to love someone as special as you.

<br><br>

Forever Yours ❤️

</p>

</div>

</section>

<section>

<h1 class="title">

My Promises 🌹

</h1>

<div class="cards">

<div class="card">

<h2>🤍 Trust</h2>

<p>

I promise to always protect your trust.

</p>

</div>

<div class="card">

<h2>🌸 Respect</h2>

<p>

I promise to always respect your feelings,
your decisions,
and your happiness.

</p>

</div>

<div class="card">

<h2>💖 Better Me</h2>

<p>

Every single day,
I'll work on becoming a better person than yesterday.

</p>

</div>

<div class="card">

<h2>🫶 Always There</h2>

<p>

No matter where life takes us,

I'll always wish the best for you

and always care about your happiness.

</p>

</div>

</div>

</section> 
<section id="final">

<h1 class="title">
One Last Thing... ❤️
</h1>

<div class="letter" style="text-align:center;">

<h2 style="font-size:42px;margin-bottom:20px;">
Will You Forgive Me? 🥺
</h2>

<p style="font-size:22px;line-height:2;">

I don't expect everything to become perfect overnight.

I only hope you can see that every word on this page
comes from the deepest part of my heart.

Thank you for loving me,
supporting me,
and giving me countless beautiful memories.

No matter what happens,

You will always be special to me.

❤️

</p>

<br>

<button onclick="showLove()">
❤️ Yes
</button>

<button onclick="needTime()"
style="margin-left:15px;background:#ff7aa8;color:white;">
🥹 Need Time
</button>

</div>

</section>

<footer style="padding:60px 20px;text-align:center;">

<h2>
Made With Infinite Love ❤️
</h2>

<p style="margin-top:15px;">
This website was made only for you.
</p>

</footer>

<script>

const PASSWORD="10-01-2022";

function checkPassword(){

let pass=document.getElementById("password").value;

if(pass===PASSWORD){

document.getElementById("passwordScreen").style.opacity="0";

createHearts();

setTimeout(function(){

document.getElementById("passwordScreen").style.display="none";

},1000);

}else{

document.getElementById("wrong").innerHTML="❌ Wrong Password";

}

}

document.addEventListener("keydown",function(e){

if(e.key==="Enter" && document.getElementById("passwordScreen").style.display!="none"){

checkPassword();

}

});

function showLove(){

createHearts();

alert("❤️ Thank You...\n\nNo matter what happens,\nI'll always respect you,\ncare for you,\nand keep becoming a better person.\n\nForever Yours ❤️");

}

function needTime(){

alert("🥹 I understand.\n\nTake all the time you need.\nI'll patiently wait.");

}

function createHearts(){

for(let i=0;i<60;i++){

let heart=document.createElement("div");

heart.innerHTML="💖";

heart.style.position="fixed";

heart.style.left=Math.random()*100+"vw";

heart.style.top="100vh";

heart.style.fontSize=(20+Math.random()*20)+"px";

heart.style.zIndex="99999";

heart.style.transition="all 4s linear";

document.body.appendChild(heart);

setTimeout(function(){

heart.style.top="-120px";

heart.style.opacity="0";

heart.style.transform="rotate(720deg)";

},50);

setTimeout(function(){

heart.remove();

},4000);

}

}

</script>

</body>

</html> 
