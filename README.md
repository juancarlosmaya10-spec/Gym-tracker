# Gym-tracker
index.html
<!DOCTYPE html>
<html>
<head>
  <title>Gym AI Coach</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body { font-family: Arial; padding: 20px; background:#111; color:#fff; }
    button { padding:10px; margin:5px; border:none; border-radius:8px; }
    .card { background:#222; padding:15px; margin-bottom:10px; border-radius:10px; }
  </style>
</head>

<body>

<h2>💪 Gym AI Coach</h2>

<select id="day">
  <option>Push</option>
  <option>Pull</option>
  <option>Upper</option>
</select>

<div id="exercises"></div>

<script>
const routines = {
  Push: ["Press banca","Press hombro","Fondos"],
  Pull: ["Dominadas","Remo","Curl bíceps"],
  Upper: ["Press banca","Remo","Curl bíceps","Tríceps"]
};

let log = JSON.parse(localStorage.getItem("gymLog")) || [];

function save(){ localStorage.setItem("gymLog", JSON.stringify(log)); }

function addSet(ex){
  let w = prompt("Peso");
  let r = prompt("Reps");
  if(!w||!r) return;

  log.push({
    ex,
    w:+w,
    r:+r,
    date:new Date().toLocaleDateString()
  });

  save();
  render();
}

function getLast(ex){
  return log.filter(e=>e.ex===ex).slice(-1)[0];
}

function getTip(ex){
  let last = getLast(ex);
  if(!last) return "Empieza ligero";
  if(last.r>=10) return "🔥 Sube peso";
  if(last.r>=8) return "📈 Intenta +1 rep";
  return "⚠️ Baja peso";
}

function render(){
  let day = document.getElementById("day").value;
  let html="";

  routines[day].forEach(ex=>{
    let last = getLast(ex);

    html+=`
    <div class='card'>
      <b>${ex}</b><br>
      ${last ? last.w + "kg x " + last.r : "Sin datos"}<br>
      <small>${getTip(ex)}</small><br><br>
      <button onclick="addSet('${ex}')">+ Serie</button>
    </div>`;
  });

  document.getElementById("exercises").innerHTML = html;
}

document.getElementById("day").onchange = render;
render();
</script>

</body>
</html>
