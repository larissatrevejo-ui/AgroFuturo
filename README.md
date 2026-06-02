<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agro Forte, Futuro Sustentável</title>

    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>🌱 Agro Forte, Futuro Sustentável</h1>
    <p>Equilíbrio entre produção e meio ambiente</p>
</header>

<section class="banner">
    <img src="imagens/agro.jpg" alt="Agricultura sustentável">
</section>

<section class="sobre">
    <h2>O que é Agricultura Sustentável?</h2>

    <p>
        A agricultura sustentável busca produzir alimentos de qualidade
        preservando os recursos naturais para as futuras gerações.
    </p>

    <p>
        Ela utiliza técnicas que reduzem impactos ambientais,
        economizam água e protegem o solo.
    </p>
</section>

<section class="cards">

    <div class="card">
        <h3>💧 Economia de Água</h3>
        <p>
            Sistemas de irrigação inteligentes ajudam a reduzir o desperdício.
        </p>
    </div>

    <div class="card">
        <h3>🌳 Preservação Ambiental</h3>
        <p>
            A proteção das florestas mantém a biodiversidade e o clima equilibrado.
        </p>
    </div>

    <div class="card">
        <h3>🚜 Tecnologia no Campo</h3>
        <p>
            Sensores e inteligência artificial aumentam a produtividade.
        </p>
    </div>

</section>

<section class="estatisticas">

    <h2>Impactos Positivos</h2>

    <div class="numeros">

        <div class="numero">
            <h3 id="agua">0</h3>
            <p>Litros economizados</p>
        </div>

        <div class="numero">
            <h3 id="arvores">0</h3>
            <p>Árvores preservadas</p>
        </div>

        <div class="numero">
            <h3 id="familias">0</h3>
            <p>Famílias beneficiadas</p>
        </div>

    </div>

</section>

<section class="acao">

    <h2>Você sabia?</h2>

    <button id="botao">
        Clique para descobrir
    </button>

    <p id="mensagem"></p>

</section>

<footer>
    <p>
        Projeto desenvolvido para o Concurso Agrinho 2026
    </p>
</footer>

<script src="script.js"></script>

</body>
</html>*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:Arial, sans-serif;
    background:#f4fff4;
    color:#333;
}

header{
    background:#2e7d32;
    color:white;
    text-align:center;
    padding:30px;
}

header h1{
    margin-bottom:10px;
}

.banner img{
    width:100%;
    height:450px;
    object-fit:cover;
}

.sobre{
    padding:40px;
    text-align:center;
}

.sobre h2{
    margin-bottom:20px;
    color:#2e7d32;
}

.cards{
    display:flex;
    justify-content:center;
    gap:20px;
    flex-wrap:wrap;
    padding:30px;
}

.card{
    background:white;
    width:300px;
    padding:20px;
    border-radius:12px;
    box-shadow:0 0 10px rgba(0,0,0,0.1);
    transition:0.3s;
}

.card:hover{
    transform:translateY(-10px);
}

.card h3{
    color:#2e7d32;
    margin-bottom:10px;
}

.estatisticas{
    background:#e8f5e9;
    padding:40px;
    text-align:center;
}

.numeros{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:40px;
    margin-top:20px;
}

.numero h3{
    font-size:40px;
    color:#1b5e20;
}

.acao{
    text-align:center;
    padding:40px;
}

button{
    background:#43a047;
    color:white;
    border:none;
    padding:15px 25px;
    border-radius:8px;
    cursor:pointer;
    font-size:16px;
}

button:hover{
    background:#2e7d32;
}

#mensagem{
    margin-top:20px;
    font-size:20px;
    color:#1b5e20;
    font-weight:bold;
}

footer{
    background:#1b5e20;
    color:white;
    text-align:center;
    padding:20px;
}

@media(max-width:768px){

    .banner img{
        height:250px;
    }

    .card{
        width:90%;
    }

}let agua = 0;
let arvores = 0;
let familias = 0;

const contador = setInterval(() => {

    if (agua < 5000) {
        agua += 50;
        document.getElementById("agua").innerText = agua;
    }

    if (arvores < 1200) {
        arvores += 12;
        document.getElementById("arvores").innerText = arvores;
    }

    if (familias < 800) {
        familias += 8;
        document.getElementById("familias").innerText = familias;
    }

    if (
        agua >= 5000 &&
        arvores >= 1200 &&
        familias >= 800
    ){
        clearInterval(contador);
    }

}, 20);

const botao = document.getElementById("botao");

botao.addEventListener("click", () => {

    document.getElementById("mensagem").innerText =
    "🌱 A agricultura sustentável produz alimentos, preserva a natureza e garante recursos para as futuras gerações.";

});
