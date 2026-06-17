# jogo-adivinha-o
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Jogo de Adivinhação</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: #0f172a;
      color: white;
      padding: 40px;
    }

    h1 {
      color: #38bdf8;
    }

    input {
      padding: 10px;
      font-size: 18px;
      width: 120px;
      text-align: center;
    }

    button {
      padding: 10px 20px;
      font-size: 16px;
      margin-left: 10px;
      cursor: pointer;
      background: #38bdf8;
      border: none;
      border-radius: 6px;
    }

    button:hover {
      background: #0ea5e9;
    }

    #msg {
      margin-top: 20px;
      font-size: 20px;
    }
  </style>
</head>

<body>

  <h1>🎯 Adivinhe o Número</h1>
  <p>Escolhi um número entre 1 e 100</p>

  <input type="number" id="guess" placeholder="Digite">
  <button onclick="checkGuess()">Tentar</button>

  <p id="msg"></p>

  <script>
    let secretNumber = Math.floor(Math.random() * 100) + 1;
    let attempts = 0;

    function checkGuess() {
      let guess = Number(document.getElementById("guess").value);
      let msg = document.getElementById("msg");

      attempts++;

      if (!guess) {
        msg.textContent = "Digite um número!";
        return;
      }

      if (guess === secretNumber) {
        msg.textContent = `🎉 Acertou! Você tentou ${attempts} vezes.`;
      } else if (guess < secretNumber) {
        msg.textContent = "📉 Muito baixo!";
      } else {
        msg.textContent = "📈 Muito alto!";
      }
    }
  </script>

</body>
</html>
