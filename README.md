index.html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Para Valeria</title>

<style>
body {
  margin: 0;
  height: 100vh;
  background: linear-gradient(135deg, #fbd3e9, #fceabb);
  display: flex;
  justify-content: center;
  align-items: center;
  font-family: 'Georgia', serif;
  overflow: hidden;
  text-align: center;
}

/* Pantalla clave */
#clave {
  background: white;
  padding: 30px;
  border-radius: 18px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.3);
  width: 300px;
}

#clave input {
  padding: 10px;
  width: 90%;
  margin-top: 10px;
  border-radius: 8px;
  border: 1px solid #ccc;
}

#clave button {
  margin-top: 15px;
  padding: 10px 20px;
  background: #e75480;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

/* Solo móvil */
#solo-movil {
  display: none;
  font-size: 18px;
  padding: 30px;
}

/* Sobre */
#sobre {
  display: none;
  width: 320px;
  height: 220px;
  background: #fff;
  border: 2px solid #e75480;
  border-radius: 12px;
  justify-content: center;
  align-items: center;
  cursor: pointer;
  box-shadow: 0 10px 20px rgba(0,0,0,0.3);
}

#sobre h2 {
  color: #e75480;
}

/* Carta */
#carta {
  display: none;
  background: #fff;
  padding: 25px;
  width: 360px;
  max-height: 85vh;
  overflow-y: auto;
  border-radius: 18px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.3);
}

h1 { color: #e75480; }

p {
  font-size: 15px;
  margin-bottom: 15px;
}

.separador {
  margin: 20px 0;
  color: #e75480;
  font-size: 18px;
}

.firma {
  margin-top: 20px;
  font-style: italic;
}

/* Corazones y rosas */
.flotante {
  position: absolute;
  font-size: 22px;
  animation: flotar 7s infinite;
}

@keyframes flotar {
  0% { bottom: -30px; opacity: 0; }
  50% { opacity: 1; }
  100% { bottom: 110%; opacity: 0; }
}
</style>
</head>

<body>

<div id="solo-movil">
  💗 Esta carta fue hecha solo para verse desde un celular 📱
</div>

<div id="clave">
  <h2>🔒 Carta privada</h2>
  <p>Solo para alguien especial</p>
  <input type="password" id="pass" placeholder="Ingresá la clave">
  <br>
  <button onclick="verificar()">Entrar</button>
  <p id="error" style="color:red;"></p>
</div>

<div id="sobre" onclick="abrirCarta()">
  <h2>💌 Para Valeria</h2>
</div>

<div id="carta">
  <h1>Valeria 🌹</h1>

  <p>
Es posible que nos hayamos enamorado a una temprana edad,
pero lo que siento por ti es real, y eso nunca cambiará, bella.
  </p>

  <p>
Espero que lo nuestro sea eterno.
Quiero que seas feliz, y si es posible, conmigo.
No como amigo, sino como tu pareja.
  </p>

  <p>
Juro que te llenaré de mimos.
No sé cómo expresar todo lo que siento,
pero con esto espero que tengas claro cuánto te amo.
  </p>

  <p>
En estos meses que he estado con vos,
fui y soy la persona más feliz del mundo.
El amor que me das no puedo explicarlo solo con palabras.
  </p>

  <p>
Amo ser tu novio, amo todo de vos.
Sos perfecta, mi vida.
  </p>

  <div class="separador">🤍</div>

  <p>
No sé en qué punto estemos exactamente,
pero sí sé que me gustas y que me importa lo que tenemos.
  </p>

  <p>
Me encanta hablar contigo, pensar en ti y compartir momentos.
Me gustaría que esto pudiera ser algo más,
si algún día tú también lo sientes así.
  </p>

  <p>
No hay apuro ni promesas, solo sinceridad.
Quería que lo supieras 🤍
  </p>

  <div class="firma">
    — Con todo mi corazón 💗
  </div>

  <!-- Música -->
  <div style="margin-top:20px;">
    <iframe width="100%" height="80"
      src="https://www.youtube.com/embed/Y2eK7bV3K7Y?autoplay=1"
      frameborder="0"
      allow="autoplay">
    </iframe>
  </div>
</div>

<script>
// Solo móvil
if (window.innerWidth > 768) {
  document.getElementById("solo-movil").style.display = "block";
  document.getElementById("clave").style.display = "none";
}

function verificar() {
  const clave = document.getElementById("pass").value;
  if (clave === "valeria") {
    document.getElementById("clave").style.display = "none";
    document.getElementById("sobre").style.display = "flex";
  } else {
    document.getElementById("error").innerText = "Clave incorrecta 💔";
  }
}

function abrirCarta() {
  document.getElementById("sobre").style.display = "none";
  document.getElementById("carta").style.display = "block";
  crearFlotantes();
}

function crearFlotantes() {
  const simbolos = ["❤","🌹","❤","🌹"];
  for (let i = 0; i < 35; i++) {
    let f = document.createElement("div");
    f.className = "flotante";
    f.innerHTML = simbolos[Math.floor(Math.random() * simbolos.length)];
    f.style.left = Math.random() * 100 + "vw";
    f.style.animationDelay = Math.random() * 6 + "s";
    document.body.appendChild(f);
  }
}
</script>

</body>
</html>
