
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meu blog tech</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>Meu blog tech</h1>
    <p>Vou compartilhar conhecimentos sobre tecnologia e programação.</p>
</header>

<main>
    <article>
        <img src="imagem-blog.png" alt="Imagem de tecnologia">
        <div>
            <h2>Meu primeiro post</h2>
            <p class="artigo-autor">Por: Eduardo</p>
            <p>Boas-vindas ao meu blog! Aqui vou compartilhar dicas de programação e curiosidades da tecnologia.</p>
            <button>❤️ <span>0</span></button>
            <button>👍 <span>0</span></button>
        </div>
    </article>

    <article>
        <img src="imagem-blog.png" alt="Imagem de tecnologia">
        <div>
            <h2>Meu segundo post</h2>
            <p class="artigo-autor">Por: Eduardo</p>
            <p>Hoje vamos aprender um pouco mais sobre HTML, CSS e JavaScript.</p>
            <button>❤️ <span>0</span></button>
            <button>👍 <span>0</span></button>
        </div>
    </article>
</main>

<script src="script.js"></script>
</body>
</html>


body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #f2f2f2;
}

header {
    background-color: #1769aa;
    color: white;
    text-align: center;
    padding: 25px;
}

main {
    padding: 20px;
}

article {
    display: flex;
    gap: 20px;
    background-color: white;
    padding: 20px;
    margin-bottom: 20px;
    border-radius: 10px;
}

article img {
    width: 180px;
    object-fit: cover;
}

button {
    padding: 8px 15px;
    cursor: pointer;
}



let botoes = document.querySelectorAll("button");

botoes.forEach(function (botao) {
    let curtiu = false;

    botao.addEventListener("click", botaoClicado);

    function botaoClicado() {
        let texto = botao.querySelector("span");

        if (curtiu === false) {
            texto.textContent++;
            curtiu = true;
        } else {
            texto.textContent--;
            curtiu = false;
        }
    }
});
