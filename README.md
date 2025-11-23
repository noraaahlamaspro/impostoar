<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>El Impostor Espacial</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@500&display=swap');

body {
  margin: 0;
  font-family: 'Orbitron', sans-serif;
  background: radial-gradient(circle at 50% 50%, #0b0c2d, #000);
  color: #fff;
  overflow-x: hidden;
}

h1 {
  text-align: center;
  color: #00fff0;
  margin: 20px 0;
  text-shadow: 0 0 15px #00fff0;
}

.card {
  max-width: 500px;
  background: rgba(20, 20, 40, 0.85);
  margin: 20px auto;
  padding: 25px;
  border-radius: 15px;
  box-shadow: 0 0 30px rgba(0, 255, 240, 0.5);
}

input[type="text"], input[type="number"] {
  width: 100%;
  padding: 10px;
  margin-top: 5px;
  margin-bottom: 15px;
  border-radius: 10px;
  border: none;
  background: rgba(50,50,70,0.8);
  color: #fff;
  font-size: 16px;
}

button {
  width: 100%;
  padding: 12px;
  margin-top: 10px;
  border: none;
  border-radius: 10px;
  font-size: 16px;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 0 15px #00fff0;
}

#players .player {
  display: flex;
  margin-top: 5px;
}

#players input {
  flex: 1;
  padding: 8px;
  border-radius: 8px;
  border: none;
  background: rgba(50,50,70,0.8);
  color: #fff;
  font-size: 16px;
}

.removeBtn {
  margin-left: 5px;
  background: #ff3d3d;
  color: white;
  border-radius: 5px;
  padding: 0 10px;
  cursor: pointer;
}

#overlay {
  display: none;
  position: fixed;
  top: 0; left: 0;
  width: 100%; height: 100%;
  background: rgba(0,0,0,0.95);
  z-index: 100;
  justify-content: center;
  align-items: center;
  color: #00fff0;
  font-size: 28px;
  text-align: center;
  flex-direction: column;
}

.role-card {
  padding: 25px;
  border-radius: 15px;
  font-size: 20px;
  font-weight: bold;
  margin-top: 15px;
  text-align: center;
  background: rgba(0, 255, 240, 0.1);
  box-shadow: 0 0 20px rgba(0, 255, 240, 0.5);
  transition: all 0.5s ease;
}

.role-impostor { background: rgba(255, 0, 0, 0.3); box-shadow: 0 0 20px red; }
.role-inocente { background: rgba(0, 255, 0, 0.2); box-shadow: 0 0 15px green; }

.card-title {
  font-size: 22px;
  color: #00fff0;
  text-shadow: 0 0 8px #00fff0;
}
</style>
</head>
<body>

<h1>El Impostor Espacial</h1>

<div class="card">
  <label>Tema:</label>
  <input id="tema" type="text" placeholder="Ej: Animales">

  <label>Palabra:</label>
  <input id="palabra" type="text" placeholder="Ej: Tigre">

  <label>Pista:</label>
  <input id="pista" type="text" placeholder="Ej: Selva">

  <h3>Jugadores:</h3>
  <div id="players"></div>
  <button onclick="addPlayer()" style="background:#9C27B0; color:white;">Añadir jugador</button>

  <label>Número de impostores:</label>
  <input id="impostores" type="number" min="1" value="1">

  <button onclick="generarRoles()" style="background:#4CAF50; color:white;">Empezar partida</button>

  <div id="roleBox"></div>
  <button onclick="siguienteJugador()" style="background:#2196F3; color:white; display:none;" id="nextBtn">Siguiente jugador</button>
  <button onclick="reiniciarJuego()" style="background:#ff9800; color:white;">Reiniciar partida</button>
</div>

<div id="overlay">Preparar siguiente jugador...</div>

<script>
let roster = [];
let roles = [];
let index = 0;

const temas = [
  {tema: 'Comida', palabras:[{p:'Sushi', pista:'Japón'}, {p:'Pizza', pista:'Italia'}, {p:'Taco', pista:'México'}]},
  {tema: 'Animales', palabras:[{p:'Tigre', pista:'Selva'}, {p:'Elefante', pista:'Sabana'}, {p:'Delfín', pista:'Mar'}]},
  {tema: 'Tecnología', palabras:[{p:'Laptop', pista:'Trabajo'}, {p:'Smartphone', pista:'Comunicación'}]}
];

function addPlayer(name = "") {
  const div = document.createElement("div");
  div.className = "player";
  div.innerHTML = `<input type='text' class='pName' placeholder='Nombre del jugador' value='${name}'> 
                   <button class='removeBtn' onclick='this.parentElement.remove()'>X</button>`;
  document.getElementById("players").appendChild(div);
}

function generarRoles() {
  let temaVal = document.getElementById('tema').value.trim();
  let palabraVal = document.getElementById('palabra').value.trim();
  let pistaVal = document.getElementById('pista').value.trim();

  if (!temaVal || !palabraVal || !pistaVal) {
    const selTema = temas[Math.floor(Math.random()*temas.length)];
    const selPal = selTema.palabras[Math.floor(Math.random()*selTema.palabras.length)];
    temaVal = temaVal || selTema.tema;
    palabraVal = palabraVal || selPal.p;
    pistaVal = pistaVal || selPal.pista;
    document.getElementById('tema').value = temaVal;
    document.getElementById('palabra').value = palabraVal;
    document.getElementById('pista').value = pistaVal;
  }

  const impostores = parseInt(document.getElementById('impostores').value);
  roster = [];
  document.querySelectorAll('.pName').forEach(input => {
    if(input.value.trim() !== "") roster.push(input.value.trim());
  });

  if (roster.length < 2) { alert("Añade al menos 2 jugadores."); return; }
  if (impostores >= roster.length) { alert("Debe haber menos impostores que jugadores."); return; }

  const copia = [...roster].sort(() => Math.random() - 0.5);
  const impList = copia.slice(0, impostores);

  roles = roster.map(name => ({
    jugador: name,
    tipo: impList.includes(name) ? 'IMPOSTOR' : 'INOCENTE',
    texto: impList.includes(name) ? 'Pista: ' + pistaVal : 'Palabra: ' + palabraVal
  })).sort(() => Math.random() - 0.5);

  index = 0;
  mostrarRol();
}

function mostrarRol() {
  if (index >= roles.length) {
    roleBox.innerHTML = 'Todos los roles ya han sido mostrados.';
    nextBtn.style.display = 'none';
    return;
  }

  overlay.style.display = 'flex';
  setTimeout(() => {
    overlay.style.display = 'none';
    const rol = roles[index];
    roleBox.innerHTML = `
      <div class="role-card ${rol.tipo==='IMPOSTOR'?'role-impostor':'role-inocente'}">
        <div class="card-title">${rol.jugador}</div>
        <div>${rol.tipo}</div>
        <div>${rol.tipo==='IMPOSTOR'?rol.texto:'Palabra: ' + rol.texto.split(': ')[1]}</div>
      </div>`;
    nextBtn.style.display = 'block';
  }, 500);
}

function siguienteJugador() {
  index++;
  mostrarRol();
}

function reiniciarJuego() {
  roster = [];
  roles = [];
  index = 0;
  document.getElementById('players').innerHTML = '';
  document.getElementById('roleBox').innerHTML = '';
  nextBtn.style.display = 'none';
  addPlayer("Jugador 1");
  addPlayer("Jugador 2");
}

// inicial
const overlay = document.getElementById('overlay');
const roleBox = document.getElementById('roleBox');
const nextBtn = document.getElementById('nextBtn');
addPlayer("Jugador 1");
addPlayer("Jugador 2");
addPlayer("Jugador 3");
addPlayer("Jugador 4");
</script>
</body>
</html>
