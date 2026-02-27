# Carta-para-Helo-sa-
🔥 “Heloísa, clique e descubra que meu coração sempre foi seu.” 🔥
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para Heloísa ❤️</title>

<style>
body {
    margin: 0;
    font-family: 'Georgia', serif;
    background: linear-gradient(135deg, #ff758c, #ff7eb3);
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    text-align: center;
    overflow: hidden;
}

.container {
    background: white;
    padding: 40px;
    border-radius: 20px;
    box-shadow: 0 15px 40px rgba(0,0,0,0.2);
    max-width: 600px;
}

button {
    padding: 15px 30px;
    font-size: 18px;
    border: none;
    border-radius: 30px;
    background-color: #e91e63;
    color: white;
    cursor: pointer;
    transition: 0.3s;
}

button:hover {
    background-color: #c2185b;
    transform: scale(1.05);
}

.carta {
    display: none;
    margin-top: 20px;
    animation: fadeIn 2s ease-in-out;
}

@keyframes fadeIn {
    from {opacity: 0;}
    to {opacity: 1;}
}
</style>
</head>

<body>

<div class="container">
    <h1>Heloísa ❤️</h1>
    <p>Clique abaixo para abrir meu coração...</p>
    
    <button onclick="abrirCarta()">💖 Abrir meu coração</button>

    <div class="carta" id="carta">
        <p>
        Minha Heloísa,<br><br>
        Desde que você entrou na minha vida, tudo ganhou cor e sentido.
        Seu sorriso é minha paz, seu abraço é meu lar,
        e meu coração agora tem nome: o seu.<br><br>

        Eu te amo de um jeito intenso, verdadeiro e sem medo.
        Quero você no meu presente e no meu futuro.
        Você é o amor da minha vida. ❤️🔥
        </p>

        <p><strong>Com todo meu coração,<br>Maciel 💍✨</strong></p>
    </div>
</div>

<script>
function abrirCarta() {
    document.getElementById("carta").style.display = "block";
}
</script>

</body>
</html>
