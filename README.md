<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SUS Digital - Agendamento Inteligente</title>
  <style>
    :root {
      --primary: #0056b3;
      --primary-hover: #003d80;
      --bg: #f4f7f6;
      --surface: #ffffff;
      --text: #333333;
      --border: #e0e0e0;
      --success: #28a745;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      padding: 20px;
    }

    .app-container {
      width: 100%;
      max-width: 480px;
      background-color: var(--surface);
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.1);
      overflow: hidden;
    }

    header {
      background-color: var(--primary);
      color: white;
      padding: 20px;
      text-align: center;
    }

    header h1 {
      font-size: 1.4rem;
      margin-bottom: 4px;
    }

    header p {
      font-size: 0.85rem;
      opacity: 0.9;
    }

    main {
      padding: 20px;
    }

    .form-group {
      margin-bottom: 16px;
    }

    label {
      display: block;
      font-size: 0.9rem;
      font-weight: 600;
      margin-bottom: 6px;
    }

    input, select {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 0.95rem;
      outline: none;
    }

    input:focus, select:focus {
      border-color: var(--primary);
    }

    .btn-submit {
      width: 100%;
      background-color: var(--primary);
      color: white;
      border: none;
      padding: 12px;
      font-size: 1rem;
      font-weight: bold;
      border-radius: 6px;
      cursor: pointer;
      transition: background 0.2s;
    }

    .btn-submit:hover {
      background-color: var(--primary-hover);
    }

    .card-confirmacao {
      margin-top: 20px;
      padding: 16px;
      border: 1px solid var(--success);
      background-color: #eafaf1;
      border-radius: 6px;
      display: none;
    }

    .card-confirmacao h3 {
      color: var(--success);
      font-size: 1.1rem;
      margin-bottom: 8px;
    }

    .card-confirmacao p {
      font-size: 0.9rem;
      margin-bottom: 4px;
    }
  </style>
</head>
<body>

  <div class="app-container">
    <header>
      <h1>SUS Digital</h1>
      <p>Agendamento Rápido na sua UBS</p>
    </header>

    <main>
      <form id="agendamentoForm">
        <div class="form-group">
          <label for="cartaoSus">Número do Cartão SUS</label>
          <input type="text" id="cartaoSus" placeholder="000 0000 0000 0000" maxlength="15" required>
        </div>

        <div class="form-group">
          <label for="unidade">Unidade de Saúde (UBS)</label>
          <select id="unidade" required>
            <option value="">Selecione a unidade próxima</option>
            <option value="UBS Centro">UBS Centro</option>
            <option value="UBS Bairro Novo">UBS Bairro Novo</option>
            <option value="UBS Vila Maria">UBS Vila Maria</option>
          </select>
        </div>

        <div class="form-group">
          <label for="especialidade">Especialidade / Serviço</label>
          <select id="especialidade" required>
            <option value="">Selecione o serviço</option>
            <option value="Clínica Geral">Clínica Geral</option>
            <option value="Pediatria">Pediatria</option>
            <option value="Odontologia">Odontologia</option>
            <option value="Enfermagem (Vacinas / Curativos)">Enfermagem (Vacinas / Curativos)</option>
          </select>
        </div>

        <div class="form-group">
          <label for="data">Data do Atendimento</label>
          <input type="date" id="data" required>
        </div>

        <div class="form-group">
          <label for="horario">Horário Disponível</label>
          <select id="horario" required>
            <option value="">Escolha um horário</option>
            <option value="08:00">08:00</option>
            <option value="10:00">10:00</option>
            <option value="13:30">13:30</option>
            <option value="15:00">15:00</option>
          </select>
        </div>

        <button type="submit" class="btn-submit">Confirmar Agendamento</button>
      </form>

      <div id="confirmacao" class="card-confirmacao">
        <h3>Agendamento Confirmado!</h3>
        <p><strong>UBS:</strong> <span id="resUnidade"></span></p>
        <p><strong>Serviço:</strong> <span id="resEspecialidade"></span></p>
        <p><strong>Data/Hora:</strong> <span id="resDataHora"></span></p>
        <p><strong>Cartão SUS:</strong> <span id="resCartao"></span></p>
      </div>
    </main>
  </div>

  <script>
    document.getElementById('agendamentoForm').addEventListener('submit', function(e) {
      e.preventDefault();

      // Coleta dos dados do formulário
      const cartao = document.getElementById('cartaoSus').value;
      const unidade = document.getElementById('unidade').value;
      const especialidade = document.getElementById('especialidade').value;
      const data = document.getElementById('data').value;
      const horario = document.getElementById('horario').value;

      // Formatação da data (AAAA-MM-DD para DD/MM/AAAA)
      const dataFormatada = data.split('-').reverse().join('/');

      // Exibição do comprovante
      document.getElementById('resCartao').textContent = cartao;
      document.getElementById('resUnidade').textContent = unidade;
      document.getElementById('resEspecialidade').textContent = especialidade;
      document.getElementById('resDataHora').textContent = `${dataFormatada} às ${horario}`;

      // Exibir o card de confirmação
      document.getElementById('confirmacao').style.display = 'block';

      // Limpar formulário
      document.getElementById('agendamentoForm').reset();
    });
  </script>

</body>
</html>
