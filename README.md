<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para mi milagrito 💖</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Georgia', serif;
    background: linear-gradient(135deg,#ffdde1,#ee9ca7);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    overflow:hidden;
}

/* Contenedor estilo app */
.app{
    width:360px;
    height:640px;
    background:white;
    border-radius:30px;
    box-shadow:0 20px 50px rgba(0,0,0,0.25);
    position:relative;
    overflow:hidden;
}

/* Pantallas */
.screen{
    position:absolute;
    width:100%;
    height:100%;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:25px;
    transition:0.8s;
}

/* Sobre */
.envelope{
    width:160px;
    height:110px;
    background:#ff4d6d;
    position:relative;
    cursor:pointer;
    border-radius:10px;
    margin:20px 0;
}

.envelope:before{
    content:"";
    position:absolute;
    top:0;
    left:0;
    width:0;
    height:0;
    border-left:80px solid transparent;
    border-right:80px solid transparent;
    border-bottom:55px solid #ff758f;
    transition:0.8s;
    transform-origin:top;
}

.open:before{
    transform:rotateX(180deg);
}

/* Carta */
.letter{
    display:none;
    padding:25px;
    overflow-y:auto;
    font-size:15px;
    line-height:1.7;
}

.letter h2{
    margin-bottom:15px;
}

/* Corazones */
.heart{
    position:absolute;
    bottom:-20px;
    font-size:20px;
    animation:float 6s linear infinite;
}

@keyframes float{
    0%{transform:translateY(0);opacity:1;}
    100%{transform:translateY(-700px);opacity:0;}
}

button{
    margin-top:20px;
    padding:10px 20px;
    border:none;
    border-radius:20px;
    background:#ff4d6d;
    color:white;
    cursor:pointer;
    font-size:14px;
}
</style>
</head>
<body>

<div class="app">

    <!-- Pantalla inicial -->
    <div class="screen" id="inicio">
        <h2>✨ Tengo algo especial para ti ✨</h2>
        <div class="envelope" id="sobre" onclick="abrirCarta()"></div>
        <p>Toca el sobre, mi milagrito 💌</p>
    </div>

    <!-- Carta -->
    <div class="screen letter" id="carta">
        <h2>Mi milagrito 💖</h2>

        <p>
        Llegaste a mi vida como llegan los milagros:
        en silencio… pero cambiándolo todo.
        Desde que apareciste, mi mundo tiene más luz,
        mis días más sentido y mi corazón un nombre: el tuyo.
        </p>

        <p>
        Eres mi calma cuando todo tiembla,
        mi sonrisa inesperada,
        mi pensamiento favorito antes de dormir.
        </p>

        <p>
        Si el amor pudiera escribirse en el cielo,
        cada estrella llevaría tu nombre.
        Y si volviera a nacer,
        volvería a buscarte…
        porque tú eres mi destino más bonito.
        </p>

        <p><strong>Feliz San Valentín ❤️</strong></p>
        <p style="text-align:right;"><strong>Con todo mi amor 💕</strong></p>

        <button onclick="toggleMusica()">🎵 Pausar / Reproducir Música</button>
    </div>

</div>

<!-- Música romántica -->
<audio id="musica" loop>
    <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mp3">
</audio>

<script>
function abrirCarta(){
    document.getElementById("sobre").classList.add("open");

    setTimeout(()=>{
        document.getElementById("inicio").style.display="none";
        document.getElementById("carta").style.display="flex";
        lanzarCorazones();
        document.getElementById("musica").play();
    },800);
}

function lanzarCorazones(){
    setInterval(()=>{
        let heart=document.createElement("div");
        heart.className="heart";
        heart.innerHTML="❤️";
        heart.style.left=Math.random()*100+"%";
        heart.style.fontSize=(Math.random()*15+15)+"px";
        document.querySelector(".app").appendChild(heart);
        setTimeout(()=>{heart.remove();},6000);
    },300);
}

function toggleMusica(){
    let audio=document.getElementById("musica");
    if(audio.paused){
        audio.play();
    }else{
        audio.pause();
    }
}
</script>

</body>
</html>
