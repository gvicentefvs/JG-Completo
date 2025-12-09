# JG-Completo
Um Jogo para aumentar a <!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Jogo Sensual & Manuais</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
  body { font-family: Arial; background:#111; color:#fff; margin:0; padding:0; }
  .menu { display:flex; justify-content:center; background:#222; padding:10px; flex-wrap:wrap; }
  .menu button { margin:5px; padding:10px 20px; font-size:16px; cursor:pointer; background:#444; color:#fff; border:none; border-radius:5px; }
  .menu button:hover { background:#555; }
  .aba { display:none; padding:20px; }
  .carta { margin-top:20px; background:#222; padding:20px; border-radius:10px; }
  button { cursor:pointer; margin:5px; }
</style>
</head>
<body>

<!-- Menu Principal -->
<div class="menu">
  <button onclick="mostrarAba('manuais')">Manuais</button>
  <button onclick="mostrarAba('jogos')">Jogos</button>
</div>

<!-- Aba Manuais -->
<div id="manuais" class="aba">
  <h1>Manuais</h1>
  <h2>Zonas Erógenas</h2>
  <p><strong>Masculino:</strong> pênis, escroto, períneo, mamilos, pescoço, costas, coxas internas.</p>
  <p><strong>Feminino:</strong> clitóris, vulva externa, mamilos, pescoço, costas, coxas internas, nádegas.</p>
  
  <h2>Massagem Tântrica</h2>
  <p>Use óleo ou gel, explore zonas externas antes do contato íntimo, tempo por zona: 15–60s, alternando pressão e ritmo.</p>
  
  <h2>Vestimentas / Lingerie</h2>
  <p>Cores: vermelho (paixão), preto (sedução), branco (suavidade), rosa/roxo (delicadeza), azul/verde (curiosidade)</p>
  <p>Tecidos: seda/cetim (luxo e deslizamento), renda (mistério), algodão/microfibra (conforto), couro/vinil (dominação)</p>
  <p>Modelos: calcinha tailandesa, body rendado, conjunto sutiã+calcinha, meias/ligas</p>
  
  <h2>Ambientes</h2>
  <p>Casa: quarto, sala, banheiro, varanda. Privacidade, iluminação suave, música sensual, aroma agradável</p>
</div>

<!-- Aba Jogos -->
<div id="jogos" class="aba">
  <h1>Jogo 1 – Cartas Sensuais</h1>
  <div class="carta">
    <h2 id="acao">Passe óleo nas costas do parceiro</h2>
    <p id="descricao">Lingerie opcional: use o que estiver vestindo. Clima: teasing e suspense.</p>
    <p id="tempo">Tempo: 30s</p>
    <p id="nivel">Nível: 1</p>
    <button id="startBtn">Iniciar</button>
    <button id="proxNivel">Próximo nível</button>
    <button id="mesmoNivel">Manter nível</button>
    <button id="proxCarta">Próxima carta</button>
  </div>
</div>

<script>
// Controle de abas
let abas = ['manuais','jogos'];
function mostrarAba(aba){
  abas.forEach(a => document.getElementById(a).style.display = (a===aba?'block':'none'));
}

// Cartas do jogo
let cartas = [
  {acao:'Passe óleo nas costas do parceiro', descricao:'Lingerie opcional: use o que estiver vestindo. Clima: teasing e suspense.'},
  {acao:'Toque nas coxas externas', descricao:'Lingerie opcional: use o que estiver vestindo. Clima: teasing leve.'},
  {acao:'Olhar provocante nos olhos do parceiro', descricao:'Lingerie opcional: peça que revele parcialmente o corpo. Clima: provocação intensa.'},
  {acao:'Faça massagem leve na nuca', descricao:'Foque nas zonas externas e toque suave. Lingerie opcional: use o que estiver vestindo.'},
  {acao:'Toque os ombros e costas do parceiro lentamente', descricao:'Tempo de 30s, mantendo contato visual. Lingerie opcional.'}
];

let cartaAtual = 0;
let nivel = 1;
let tempo = 30;
let contador;

// Níveis descrição
let niveis = [
  {nivel:1, descricao:'Toque leve, teasing inicial. Lingerie opcional: use o que estiver vestindo. Clima: suspense.'},
  {nivel:2, descricao:'Massagem sensual média, teasing visual intenso. Lingerie opcional: peça que revele parcialmente o corpo.'},
  {nivel:3, descricao:'Toque íntimo avançado e estímulos intensos. Lingerie opcional: use o que estiver vestindo ou nada. Clima: máxima excitação.'}
];

// Carregar carta
function carregarCarta(){
  let carta = cartas[cartaAtual];
  document.getElementById('acao').innerText = carta.acao;
  document.getElementById('descricao').innerText = niveis[nivel-1].descricao;
  document.getElementById('nivel').innerText = 'Nível: ' + nivel;
  tempo = Math.floor(Math.random()*(60-15+1)+15);
  document.getElementById('tempo').innerText = 'Tempo: ' + tempo + 's';
}

// Temporizador
document.getElementById('startBtn').addEventListener('click', function(){
  clearInterval(contador);
  contador = setInterval(()=>{
    if(tempo>0){
      tempo--;
      document.getElementById('tempo').innerText='Tempo: '+tempo+'s';
    } else {
      clearInterval(contador);
      alert('Tempo da carta concluído!');
    }
  },1000);
});

// Próximo nível
document.getElementById('proxNivel').addEventListener('click', function(){
  if(nivel<3) nivel++;
  carregarCarta();
});

// Manter mesmo nível
document.getElementById('mesmoNivel').addEventListener('click', function(){
  carregarCarta();
});

// Próxima carta
document.getElementById('proxCarta').addEventListener('click', function(){
  cartaAtual = (cartaAtual+1)%cartas.length;
  carregarCarta();
});

// Inicial
carregarCarta();
</script>

</body>
</html>
