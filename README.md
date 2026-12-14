# langue
plataforma de aprendizagem de idiomas.

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="LANGUE: aprenda idiomas com lições, vocabulário e exercícios interativos.">
<title>LANGUE — Descubra novos idiomas</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:Arial,sans-serif;background:#f7f8fa;color:#172b4d}
header{background:white;padding:18px 7%;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;z-index:5}
.logo{font-size:27px;font-weight:800;letter-spacing:-1.5px}
nav a{color:#42516a;text-decoration:none;margin-left:18px;font-size:13px}
.hero{background:#172b4d;color:white;padding:65px 8%;text-align:left}
.hero small{color:#b9c9e1;letter-spacing:2px}
.hero h1{font-size:clamp(34px,7vw,58px);max-width:650px;margin:20px 0;line-height:1.08}
.hero p{color:#d5dfef;max-width:490px;line-height:1.7}
.btn{display:inline-block;background:#fff;color:#172b4d;padding:14px 22px;border:0;border-radius:9px;font-weight:bold;text-decoration:none;margin-top:24px;cursor:pointer}
section{padding:48px 7%}
h2{font-size:27px;margin-bottom:10px}
.subtitle{color:#718096;margin-bottom:25px;line-height:1.5}
.languages{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:14px}
.card{background:white;padding:22px;border:1px solid #e6eaf0;border-radius:14px;cursor:pointer;transition:.2s}
.card:hover,.card.active{border:2px solid #526d99;background:#edf2f9}
.flag{font-size:34px}
.card h3{margin:12px 0 7px}
.card p{font-size:13px;color:#718096;line-height:1.5}
.lesson{background:white;padding:25px;border-radius:15px;border:1px solid #e6eaf0;margin-top:20px}
select{padding:12px;border:1px solid #dce2eb;border-radius:8px;margin:15px 0;width:100%;max-width:300px;background:white}
.words{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:18px 0}
.word{background:#f1f4f8;padding:15px;border-radius:9px}
.word small{color:#718096}
.quiz{background:#172b4d;color:white;padding:25px;border-radius:15px;margin-top:20px}
.quiz p{margin:15px 0}
.quiz button{display:block;width:100%;text-align:left;padding:13px;margin:8px 0;border:1px solid #657a9d;border-radius:8px;background:#253d60;color:white;cursor:pointer}
.quiz button:hover{background:#405d85}
#feedback{margin-top:15px;font-weight:bold}
footer{background:#172b4d;color:#d5dfef;padding:35px 7%;text-align:center}
footer strong{font-size:25px;color:white}
@media(max-width:500px){nav a{margin-left:8px;font-size:11px}.hero{padding:48px 7%}.words{grid-template-columns:1fr 1fr}}
</style>
</head>
<body>
<header>
<div class="logo">langue.</div>
<nav>
<a href="#idiomas">Idiomas</a>
<a href="#aprender">Aprender</a>
</nav>
</header>

<div class="hero">
<small>LEARN BEYOND WORDS</small>
<h1>O mundo fala muitas línguas. Descubra a sua.</h1>
<p>Explore novos idiomas, aprenda expressões e descubra novas culturas. Sua jornada começa com uma palavra.</p>
<a class="btn" href="#idiomas">Começar a aprender ↗</a>
</div>

<section id="idiomas">
<h2>Escolha seu idioma</h2>
<p class="subtitle">Qual língua você gostaria de descobrir hoje?</p>
<div class="languages">
<div class="card active" onclick="choose('Espanhol',this)">
<div class="flag">🇪🇸</div><h3>Espanhol</h3><p>Uma nova forma de se comunicar.</p>
</div>
<div class="card" onclick="choose('Inglês',this)">
<div class="flag">🇬🇧</div><h3>Inglês</h3><p>Conecte-se com o mundo.</p>
</div>
<div class="card" onclick="choose('Francês',this)">
<div class="flag">🇫🇷</div><h3>Francês</h3><p>Descubra a língua da cultura.</p>
</div>
<div class="card" onclick="choose('Italiano',this)">
<div class="flag">🇮🇹</div><h3>Italiano</h3><p>Aprenda uma língua fascinante.</p>
</div>
</div>
</section>

<section id="aprender">
<h2>Sua primeira lição</h2>
<p class="subtitle">Aprenda palavras essenciais e teste seus conhecimentos.</p>
<div class="lesson">
<strong id="course">🇪🇸 Espanhol — Iniciante</strong>
<div class="words" id="words"></div>
</div>
<div class="quiz">
<small>DESAFIO LANGUE</small>
<h2 style="margin-top:12px">Vamos praticar?</h2>
<p id="question">Como se diz "Obrigado" em espanhol?</p>
<div id="options"></div>
<div id="feedback" aria-live="polite"></div>
</div>
</section>

<footer>
<strong>langue.</strong>
<p style="margin-top:12px">Aprender é descobrir novos mundos.</p>
<p style="font-size:12px;margin-top:18px">© 2026 LANGUE. Projeto independente de aprendizagem.</p>
</footer>

<script>
const data={
"Espanhol":{flag:"🇪🇸",words:[["Hola","Olá"],["Gracias","Obrigado(a)"],["Buenos días","Bom dia"],["¿Cómo estás?","Como está?" ]],question:'Como se diz "Obrigado" em espanhol?',options:["Hola","Gracias","Adiós"],correct:1},
"Inglês":{flag:"🇬🇧",words:[["Hello","Olá"],["Thank you","Obrigado(a)"],["Good morning","Bom dia"],["How are you?","Como está?"]],question:'Como se diz "Obrigado" em inglês?',options:["Goodbye","Hello","Thank you"],correct:2},
"Francês":{flag:"🇫🇷",words:[["Bonjour","Olá"],["Merci","Obrigado(a)"],["Bonsoir","Boa noite"],["Comment ça va?","Como está?"]],question:'Como se diz "Obrigado" em francês?',options:["Merci","Bonjour","Bonsoir"],correct:0},
"Italiano":{flag:"🇮🇹",words:[["Ciao","Olá"],["Grazie","Obrigado(a)"],["Buongiorno","Bom dia"],["Come stai?","Como está?"]],question:'Como se diz "Obrigado" em italiano?',options:["Ciao","Grazie","Arrivederci"],correct:1}
};
let current="Espanhol";
function render(){
const d=data[current];
document.getElementById("course").textContent=d.flag+" "+current+" — Iniciante";
document.getElementById("words").innerHTML=d.words.map(w=>`<div class="word"><strong>${w[0]}</strong><br><small>${w[1]}</small></div>`).join("");
document.getElementById("question").textContent=d.question;
document.getElementById("feedback").textContent="";
document.getElementById("options").innerHTML=d.options.map((o,i)=>`<button onclick="check(${i})">${o}</button>`).join("");
}
function choose(name,element){
current=name;
document.querySelectorAll(".card").forEach(c=>c.classList.remove("active"));
element.classList.add("active");
render();
}
function check(i){
const d=data[current];
document.getElementById("feedback").textContent=i===d.correct?"✓ Muito bem! Resposta correta!":"Tente novamente! Revise as palavras acima.";
document.getElementById("feedback").style.color=i===d.correct?"#9de5b4":"#ffd3a6";
}
render();
</script>
</body>
</html>
