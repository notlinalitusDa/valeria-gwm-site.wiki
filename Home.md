<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Valéria Pereira Crispim | Embaixadora GWM</title>
  <style>
    /* =================== ESTILO GLOBAL =================== */
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f5f7fa;
      color: #333;
    }

    header {
      background-color: #002b5b;
      color: white;
      text-align: center;
      padding: 2rem 1rem;
    }

    header h1 {
      margin: 0;
      font-size: 2rem;
    }

    header p {
      margin-top: 0.5rem;
      font-size: 1.1rem;
    }

    section {
      max-width: 1000px;
      margin: 2rem auto;
      padding: 1rem;
    }

    .sobre {
      background: white;
      border-radius: 10px;
      padding: 2rem;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }

    .sobre h2 {
      color: #002b5b;
    }

    .sobre p {
      line-height: 1.6;
    }

    .carros {
      margin-top: 3rem;
    }

    .carros h2 {
      text-align: center;
      color: #002b5b;
    }

    .lista-carros {
      display: flex;
      flex-wrap: wrap;
      gap: 1.5rem;
      justify-content: center;
    }

    .carro {
      background: white;
      border-radius: 10px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      overflow: hidden;
      width: 280px;
      transition: transform 0.2s;
    }

    .carro:hover {
      transform: translateY(-5px);
    }

    .carro img {
      width: 100%;
      height: 180px;
      object-fit: cover;
    }

    .carro-info {
      padding: 1rem;
    }

    .carro-info h3 {
      margin: 0 0 0.5rem;
    }

    .whatsapp-btn {
      display: inline-block;
      background-color: #25d366;
      color: white;
      text-decoration: none;
      padding: 0.7rem 1rem;
      border-radius: 5px;
      font-weight: bold;
      transition: background-color 0.3s;
    }

    .whatsapp-btn:hover {
      background-color: #1ebe5b;
    }

    footer {
      background: #002b5b;
      color: white;
      text-align: center;
      padding: 1rem;
      margin-top: 3rem;
    }

    /* Formulário para adicionar carros */
    .add-carro-form {
      background: #fff;
      border-radius: 10px;
      padding: 1rem;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
      margin-bottom: 2rem;
    }

    .add-carro-form input {
      padding: 0.5rem;
      margin: 0.3rem;
      width: 30%;
    }

    .add-carro-form button {
      padding: 0.5rem 1rem;
      background-color: #002b5b;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    .add-carro-form button:hover {
      background-color: #014099;
    }
  </style>
</head>

<body>
  <header>
    <h1>Valéria Pereira Crispim</h1>
    <p>Embaixadora da Marca GWM | Especialista em Carros Híbridos e Elétricos</p>
  </header>

  <section class="sobre">
    <h2>Sobre Valéria</h2>
    <p>
      Casada com Anilton Sutil da Silva, Analista de Controle de Crédito, e mãe de duas meninas — Sophia (09 anos) e Isabelly (14 anos) — 
      Valéria é uma mulher determinada e apaixonada pelo que faz.
    </p>
    <p>
      Como <strong>Embaixadora da GWM</strong>, dedica-se com atenção e compromisso a cada cliente, transformando o processo de venda 
      em uma experiência de confiança e relacionamento duradouro.
    </p>
    <p>
      Seu objetivo vai muito além de atingir metas: é conquistar cada cliente com sua garra, dedicação e excelência em cada negócio.
    </p>
  </section>

  <section class="carros">
    <h2>Modelos em Destaque</h2>

    <!-- Formulário para adicionar novos carros -->
    <div class="add-carro-form">
      <input type="text" id="nomeCarro" placeholder="Nome do carro" />
      <input type="text" id="imgCarro" placeholder="URL da imagem" />
      <input type="text" id="linkWhatsApp" placeholder="Link WhatsApp" />
      <button onclick="adicionarCarro()">Adicionar Carro</button>
    </div>

    <div class="lista-carros" id="listaCarros">
      <!-- Exemplo inicial -->
      <div class="carro">
        <img src="https://www.gwm.com.br/assets/images/haval-h6-hev.jpg" alt="Haval H6 HEV">
        <div class="carro-info">
          <h3>Haval H6 HEV</h3>
          <a href="https://wa.me/5599999999999?text=Olá%20Valéria!%20Tenho%20interesse%20no%20Haval%20H6%20HEV" class="whatsapp-btn" target="_blank">Falar com Valéria</a>
        </div>
      </div>
    </div>
  </section>

  <footer>
    <p>© 2025 Valéria Pereira Crispim | Embaixadora GWM | Todos os direitos reservados</p>
  </footer>

  <script>
    // Função para adicionar novos carros dinamicamente
    function adicionarCarro() {
      const nome = document.getElementById('nomeCarro').value;
      const img = document.getElementById('imgCarro').value;
      const link = document.getElementById('linkWhatsApp').value;

      if (!nome || !img || !link) {
        alert("Por favor, preencha todos os campos!");
        return;
      }

      const lista = document.getElementById('listaCarros');
      const carro = document.createElement('div');
      carro.classList.add('carro');

      carro.innerHTML = `
        <img src="${img}" alt="${nome}">
        <div class="carro-info">
          <h3>${nome}</h3>
          <a href="${link}" target="_blank" class="whatsapp-btn">Falar com Valéria</a>
        </div>
      `;

      lista.appendChild(carro);

      // Limpa os campos
      document.getElementById('nomeCarro').value = '';
      document.getElementById('imgCarro').value = '';
      document.getElementById('linkWhatsApp').value = '';
    }
  </script>
</body>
</html>
