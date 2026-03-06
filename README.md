<!DOCTYPE html>
<html>
<head>
<title>Happy Birthday Nathyia Aka</title>

<style>

body{
margin:0;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
font-family:Arial;
text-align:center;
color:white;

background-image:url("PUT-YOUR-PHOTO-LINK-HERE");
background-size:cover;
background-position:center;
overflow:hidden;
}

.overlay{
background:rgba(0,0,0,0.6);
padding:40px;
border-radius:20px;
}

h1{
font-size:55px;
}

h2{
font-size:35px;
color:gold;
}

button{
padding:12px 25px;
font-size:18px;
border:none;
border-radius:10px;
cursor:pointer;
margin-top:10px;
}

#message{
display:none;
font-size:22px;
margin-top:15px;
}

/* balloons */

.balloon{
position:absolute;
bottom:-150px;
width:80px;
animation:float 10s infinite;
}

.balloon:nth-child(1){left:10%;}
.balloon:nth-child(2){left:30%;}
.balloon:nth-child(3){left:50%;}
.balloon:nth-child(4){left:70%;}
.balloon:nth-child(5){left:90%;}

@keyframes float{
0%{transform:translateY(0);}
100%{transform:translateY(-120vh);}
}

/* fireworks */

.firework{
position:absolute;
width:5px;
height:5px;
background:white;
border-radius:50%;
animation:explode 1s ease-out infinite;
}

@keyframes explode{
0%{transform:scale(1);}
100%{transform:scale(20);opacity:0;}
}

</style>
</head>

<body>

<div class="overlay">
<h1>🎉 HAPPY BIRTHDAY 🎉</h1>
<h2>Happy 35th Birthday</h2>
<h1>Nathyia Aka ❤️</h1>

<button onclick="playSong()">🎵 Play Birthday Song</button>
<br><br>
<button onclick="showMessage()">💌 Open Secret Message</button>

<p id="message">You are an amazing person and a true blessing. Wishing you love, happiness and success always! 🎂❤️</p>

</div>

<img class="balloon" src="https://cdn-icons-png.flaticon.com/512/3468/3468377.png">
<img class="balloon" src="https://cdn-icons-png.flaticon.com/512/3468/3468377.png">
<img class="balloon" src="https://cdn-icons-png.flaticon.com/512/3468/3468377.png">
<img class="balloon" src="https://cdn-icons-png.flaticon.com/512/3468/3468377.png">
<img class="balloon" src="https://cdn-icons-png.flaticon.com/512/3468/3468377.png">

<audio id="song">
<source src="https://www2.cs.uic.edu/~i101/SoundFiles/HappyBirthday.mid">
</audio>

<script>

function playSong(){
document.getElementById("song").play();
}

function showMessage(){
document.getElementById("message").style.display="block";
}

</script>

</body>
</html><!DOCTYPE html>
<html>
<head>
<title>Happy Birthday Nathyia Aka</title>

<style>

body{
margin:0;
height:100vh;
display:flex;
justify-content:center;
align-items:center;
font-family:Arial;
text-align:center;
color:white;

background-image:url("PUT-YOUR-PHOTO-LINK-HERE");
background-size:cover;
background-position:center;
overflow:hidden;
}

.overlay{
background:rgba(0,0,0,0.6);
padding:40px;
border-radius:20px;
}

h1{
font-size:55px;
}

h2{
font-size:35px;
color:gold;
}

button{
padding:12px 25px;
font-size:18px;
border:none;
border-radius:10px;
cursor:pointer;
margin-top:10px;
}

#message{
display:none;
font-size:22px;
margin-top:15px;
}

/* balloons */

.balloon{
position:absolute;
bottom:-150px;
width:80px;
animation:float 10s infinite;
}

.balloon:nth-child(1){left:10%;}
.balloon:nth-child(2){left:30%;}
.balloon:nth-child(3){left:50%;}
.balloon:nth-child(4){left:70%;}
.balloon:nth-child(5){left:90%;}

@keyframes float{
0%{transform:translateY(0);}
100%{transform:translateY(-120vh);}
}

/* fireworks */

.firework{
position:absolute;
width:5px;
height:5px;
background:white;
border-radius:50%;
animation:explode 1s ease-out infinite;
}

@keyframes explode{
0%{transform:scale(1);}
100%{transform:scale(20);opacity:0;}
}

</style>
</head>

<body>

<div class="overlay">
<h1>🎉 HAPPY BIRTHDAY 🎉</h1>
<h2>Happy 35th Birthday</h2>
<h1>Nathyia Aka ❤️</h1>

<button onclick="playSong()">🎵 Play Birthday Song</button>
<br><br>
<button onclick="showMessage()">💌 Open Secret Message</button>

<p id="message">You are an amazing person and a true blessing. Wishing you love, happiness and success always! 🎂❤️</p>

</div>

<img class="balloon" src="https://cdn-icons-png.flaticon.com/512/3468/3468377.png">
<img class="balloon" src="https://cdn-icons-png.flaticon.com/512/3468/3468377.png">
<img class="balloon" src="https://cdn-icons-png.flaticon.com/512/3468/3468377.png">
<img class="balloon" src="https://cdn-icons-png.flaticon.com/512/3468/3468377.png">
<img class="balloon" src="https://cdn-icons-png.flaticon.com/512/3468/3468377.png">

<audio id="song">
<source src="https://www2.cs.uic.edu/~i101/SoundFiles/HappyBirthday.mid">
</audio>

<script>

function playSong(){
document.getElementById("song").play();
}

function showMessage(){
document.getElementById("message").style.display="block";
}

</script>

</body>
</html># Birthday-page
