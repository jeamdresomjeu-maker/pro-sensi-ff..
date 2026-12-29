# pro-sensi-ff..
pro-sensi-ff.
 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PRO SENSI FF</title>
  <style>
    body {
      background: #050914;
      color: white;
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 25px;
    }
    h1 { color: #00aaff; }
    .painel {
      background: #101d32;
      padding: 20px;
      border-radius: 15px;
      margin-top: 25px;
    }
    select, button {
      width: 100%;
      padding: 14px;
      margin-top: 15px;
      border-radius: 9px;
      border: none;
      font-size: 16px;
    }
    button {
      background: #008cff;
      color: white;
      font-weight: bold;
    }
    #resultado { color: #00d9ff; }
  </style>
</head>
<body>
  <h1>PRO SENSI FF</h1>
  <p>GERADOR DE SENSIBILIDADE</p>

  <div class="painel">
    <h2>Escolha seu celular</h2>
    <select id="celular">
      <option>Samsung</option>
      <option>Motorola</option>
      <option>Xiaomi</option>
      <option>iPhone</option>
    </select>

    <button onclick="gerar()">GERAR SENSIBILIDADE</button>
    <h3 id="resultado">Sua configuração aparecerá aqui</h3>
  </div>

  <script>
    function gerar() {
      document.getElementById("resultado").innerHTML =
        "Geral: 95<br>Red Dot: 90<br>2x: 85<br>4x: 80<br>AWM: 50<br>Olhadinha: 75";
    }
  </script>
</body>
</html>
