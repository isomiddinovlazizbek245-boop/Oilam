# Oilam
Bu mening shaxsiy oilam uchun yaratilgan sayt
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<title>Lazizbekning Oilasi</title>
<style>
body {
    margin: 0;
    padding: 0;
    background: linear-gradient(45deg, #ff4e50, #fc913a);
    font-family: Arial, sans-serif;
    text-align: center;
    color: white;
    overflow: hidden;
}

.box {
    margin-top: 100px;
    background: rgba(0,0,0,0.5);
    padding: 40px;
    border-radius: 20px;
    display: inline-block;
    box-shadow: 0 0 20px rgba(0,0,0,0.6);
}

h1 { font-size: 42px; }

.big-name {
    font-size: 28px;
    color: yellow;
    font-weight: bold;
    margin-top: 20px;
    animation: glow 1.5s infinite alternate;
}

@keyframes glow {
    from { text-shadow: 0 0 10px yellow; }
    to { text-shadow: 0 0 30px white; }
}

button {
    margin-top: 25px;
    padding: 12px 28px;
    font-size: 18px;
    border: none;
    border-radius: 12px;
    background-color: white;
    color: #ff4e50;
    cursor: pointer;
}

button:hover {
    background-color: #ff4e50;
    color: white;
}

/* Yuraklar animatsiyasi */
.heart {
    position: absolute;
    font-size: 20px;
    animation: fall linear infinite;
}

@keyframes fall {
    0% { transform: translateY(-10vh); opacity: 1; }
    100% { transform: translateY(110vh); opacity: 0; }
}
</style>
</head>
<body>

<div class="box">
    <h1>💖 Aziz Oilam 💖</h1>
    <p>Sizlarni juda yaxshi ko‘raman!</p>
    <div class="big-name">Sizlarning farzandingiz: LAZIZBEK ISOMIDDINOV</div>

    <!-- Tugma -->
    <button onclick="playMusic()">Qo‘shiqni boshlash 🎵</button>

    <!-- Musiqa -->
    <audio id="music" loop>
        <source src="Ulug bek Rahmatullayev - Ota-onam xoji qilaman.mp3" type="audio/mpeg">
        Sizning brauzeringiz audio tagini qo‘llab-quvvatlamaydi.
    </audio>
</div>

<!-- Yuraklar -->
<div class="heart" style="left:10vw;">💖</div>
<div class="heart" style="left:30vw;">💖</div>
<div class="heart" style="left:50vw;">💖</div>
<div class="heart" style="left:70vw;">💖</div>
<div class="heart" style="left:90vw;">💖</div>

<script>
function playMusic() {
    var audio = document.getElementById('music');
    audio.play();
}
</script>

</body>
