<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Enquete Discord</title>
<style>
  body {
    font-family: 'Arial', sans-serif;
    background: #2c2f33;
    color: #fff;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
  }
  .poll-container {
    background: #23272a;
    padding: 20px 30px;
    border-radius: 15px;
    width: 300px;
    text-align: center;
    box-shadow: 0 0 15px rgba(0,0,0,0.5);
  }
  h2 {
    margin-bottom: 15px;
    color: #7289da;
  }
  button {
    background: #7289da;
    border: none;
    color: white;
    padding: 10px 20px;
    margin: 8px 0;
    border-radius: 10px;
    cursor: pointer;
    width: 100%;
    font-size: 16px;
  }
  button:hover {
    background: #5b6eae;
  }
  .results {
    margin-top: 15px;
  }
</style>
</head>
<body>
<div class="poll-container">
  <h2>Qual sua skin favorita?</h2>
  <button onclick="vote('A')">Skin A</button>
  <button onclick="vote('B')">Skin B</button>
  <button onclick="vote('C')">Skin C</button>

  <div class="results" id="results">
    <!-- Resultados aparecerão aqui -->
  </div>
</div>

<script>
let votes = { A: 0, B: 0, C: 0 };

function vote(option) {
  votes[option]++;
  updateResults();
}

function updateResults() {
  const total = votes.A + votes.B + votes.C;
  if(total === 0) return;
  document.getElementById('results').innerHTML = `
    Skin A: ${((votes.A/total)*100).toFixed(1)}%<br>
    Skin B: ${((votes.B/total)*100).toFixed(1)}%<br>
    Skin C: ${((votes.C/total)*100).toFixed(1)}%
  `;
}
</script>
</body>
</html>
