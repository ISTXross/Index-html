<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aprenda Programação do Zero</title>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: #020617;
  color: #fff;
}

.screen { display:none; padding:40px 20px; max-width:900px; margin:auto; }
.active { display:block; }

h1 { text-align:center; }
p { text-align:center; color:#cbd5f5; }

.button {
  display:block;
  margin:15px auto;
  padding:15px;
  width:85%;
  max-width:320px;
  text-align:center;
  background: linear-gradient(90deg,#2563eb,#7c3aed);
  border-radius:12px;
  cursor:pointer;
  font-weight:bold;
}

.card {
  background:#0f172a;
  padding:20px;
  border-radius:12px;
  margin-top:20px;
  border:1px solid #1e293b;
}

.price { font-size:30px; color:#22c55e; text-align:center; }
</style>
</head>

<body>

<!-- HOME -->
<div id="home" class="screen active">
  <h1>Aprenda Programação do Zero 🚀</h1>
  <p>Mesmo sendo iniciante</p>

  <div class="price">R$ 19,90</div>

  <div class="button" onclick="go('ebook')">📘 Ver conteúdo</div>
  <div class="button" onclick="abrirCheckout()">💳 Comprar agora</div>
</div>

<!-- EBOOK -->
<div id="ebook" class="screen">
  <h1>E-book Completo</h1>

  <div class="card"><h2>Introdução</h2><p>Programação é prática.</p></div>
  <div class="card"><h2>HTML</h2><p>Estrutura dos sites.</p></div>
  <div class="card"><h2>CSS</h2><p>Design.</p></div>
  <div class="card"><h2>JavaScript</h2><p>Interatividade.</p></div>

  <div class="button" onclick="go('home')">⬅ Voltar</div>
</div>

<!-- MODAL PIX -->
<div id="modal" style="display:none; position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.8); justify-content:center; align-items:center;">

  <div style="background:#0f172a; padding:25px; border-radius:15px; width:90%; max-width:400px; text-align:center;">
    
    <h2>Pagamento via Pix</h2>
    <p style="color:#22c55e;">✔ Liberação automática após pagamento</p>

    <img src="https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=00020126720014br.gov.bcb.pix0120lpxpedro13@gmail.com0226E-book_Programacao_do_Zero520400005303986540519.905802BR5925PEDRO_HENRIQUE_ROSSINI_DA6005BAURU62290525ay0X5ANz5mghEeEayxt6uRi3Y63049FBD">

    <div class="button" onclick="copiarPix()">📋 Copiar Pix</div>
    <div class="button" onclick="liberar()">✅ Já paguei</div>

    <div style="margin-top:10px; cursor:pointer;" onclick="fecharModal()">Fechar</div>

  </div>
</div>

<!-- ÁREA LIBERADA -->
<div id="liberado" class="screen">
  <h1>🎉 Acesso Liberado</h1>
  <p>Aqui está seu material completo:</p>

  <div class="card">
    <p>👉 Aqui você pode colocar:</p>
    <p>- Link Google Drive</p>
    <p>- PDF</p>
    <p>- Vídeos</p>
  </div>
</div>

<script>
const pix = "00020126720014br.gov.bcb.pix0120lpxpedro13@gmail.com0226E-book_Programacao_do_Zero520400005303986540519.905802BR5925PEDRO_HENRIQUE_ROSSINI_DA6005BAURU62290525ay0X5ANz5mghEeEayxt6uRi3Y63049FBD";

function go(screen){
  document.querySelectorAll(".screen").forEach(s=>s.classList.remove("active"));
  document.getElementById(screen).classList.add("active");
}

function abrirCheckout(){
  document.getElementById("modal").style.display="flex";
}

function fecharModal(){
  document.getElementById("modal").style.display="none";
}

function copiarPix(){
  navigator.clipboard.writeText(pix);
  alert("Pix copiado!");
}

function liberar(){
  fecharModal();
  go("liberado");
}
</script>

</body>
</html>
