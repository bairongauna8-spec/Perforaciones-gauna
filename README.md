<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Perforaciones Gauna</title>
<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial, sans-serif;
scroll-behavior:smooth;
}

body{
background:#f5f7fa;
color:#333;
}

header{
background:#003b73;
padding:15px 8%;
display:flex;
justify-content:space-between;
align-items:center;
position:fixed;
width:100%;
top:0;
z-index:1000;
}

.logo{
color:white;
font-size:28px;
font-weight:bold;
}

nav a{
color:white;
text-decoration:none;
margin-left:20px;
font-weight:bold;
}

.hero{
height:100vh;
background:linear-gradient(rgba(0,45,90,.7),rgba(0,45,90,.7)),
url("foto-perforacion.jpg");
background-size:cover;
background-position:center;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
color:white;
padding:20px;
}

.hero h1{
font-size:60px;
margin-bottom:15px;
}

.hero p{
font-size:22px;
margin-bottom:25px;
}

.btn{
background:#00a6ff;
padding:15px 30px;
color:white;
text-decoration:none;
border-radius:10px;
font-weight:bold;
}

section{
padding:90px 8%;
}

h2{
text-align:center;
margin-bottom:40px;
color:#003b73;
font-size:36px;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:25px;
}

.card{
background:white;
padding:25px;
border-radius:15px;
box-shadow:0 5px 15px rgba(0,0,0,.1);
}

.card h3{
color:#005da8;
margin-bottom:10px;
}

.galeria{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:20px;
}

.galeria img{
width:100%;
height:300px;
object-fit:cover;
border-radius:15px;
}

.contacto{
background:#003b73;
color:white;
border-radius:20px;
padding:40px;
text-align:center;
}

.contacto p{
margin:10px 0;
font-size:20px;
}

footer{
background:#00264d;
color:white;
text-align:center;
padding:20px;
}

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
background:#25D366;
color:white;
padding:15px 20px;
border-radius:50px;
text-decoration:none;
font-weight:bold;
}
</style>
</head>
<body>
<header>
<div class="logo">PERFORACIONES GAUNA</div>
<nav>
<a href="#inicio">Inicio</a>
<a href="#servicios">Servicios</a>
<a href="#productos">Bombas</a>
<a href="#trabajos">Trabajos</a>
<a href="#contacto">Contacto</a>
</nav>
</header>
<section class="hero" id="inicio">
<div>
<h1>PERFORACIONES GAUNA</h1>
<p>
Perforaciones de agua, bombas sumergibles,
pozos ciegos y cámaras sépticas.
</p>
<a href="#contacto" class="btn">
Solicitar Presupuesto
</a>
</div>
</section>
<section>
<h2>Quiénes Somos</h2>
<p style="text-align:center;font-size:20px;max-width:900px;margin:auto;">
Somos una empresa dedicada a perforaciones de agua,
instalación y reparación de bombas sumergibles,
micro-sumergibles, pozos ciegos y cámaras sépticas.
Brindamos atención en Ciudad de Buenos Aires y toda Zona Sur,
ofreciendo soluciones confiables para hogares,
comercios e industrias.
</p>
</section>
<section id="servicios">
<h2>Nuestros Servicios</h2>
<div class="grid">
<div class="card">
<h3>Perforaciones de Agua</h3>
<p>Perforaciones con filtro y agua potable.</p>
</div>
<div class="card">
<h3>Bombas Sumergibles</h3>
<p>Instalación, cambio y reparación.</p>
</div>
<div class="card">
<h3>Micro-Sumergibles</h3>
<p>Venta, instalación y mantenimiento.</p>
</div>
<div class="card">
<h3>Pozos Ciegos</h3>
<p>Construcción y mantenimiento.</p>
</div>
<div class="card">
<h3>Cámaras Sépticas</h3>
<p>Instalación profesional.</p>
</div>
<div class="card">
<h3>Servicio Técnico</h3>
<p>Arreglos generales y cambios de bombeadores.</p>
</div>
</div>
</section>
<section id="productos">
<h2>Bombas Disponibles</h2>
<div class="grid">
<div class="card">
<h3>Bombas MEC</h3>
<p>1/2 HP - 1 HP - 1.5 HP - 2 HP</p>
</div>
<div class="card">
<h3>Bombas Vasser</h3>
<p>Equipos sumergibles de alta calidad.</p>
</div>
<div class="card">
<h3>Micro-Sumergibles</h3>
<p>Equipos para distintas profundidades.</p>
</div>
<div class="card">
<h3>Accesorios</h3>
<p>Repuestos y materiales para instalaciones.</p>
</div>
</div>
</section>
<section id="trabajos">
<h2>Trabajos Realizados</h2>
<div class="galeria">
<img src="trabajo1.jpg">
<img src="trabajo2.jpg">
<img src="trabajo3.jpg">
</div>
<div style="text-align:center;">
<a class="btn"
href="https://www.facebook.com/share/17ddrF8JpY/?mibextid=wwXIfr"
target="_blank">
Ver más trabajos en Facebook
</a>
</div>
</section>
<section id="contacto">
<h2>Contacto</h2>
<div class="contacto">
<p><strong>WhatsApp:</strong></p>
<p>📞 11 3291-2547</p>
<p>📞 11 5598-0539</p>
<br>
<p><strong>Email:</strong></p>
<p>📧 adry_de_long@hotmail.com.ar</p>
<br>
<p><strong>Zona de Atención:</strong></p>
<p>📍 Ciudad de Buenos Aires y toda Zona Sur.</p>
</div>
</section>
<footer>
<p>
© 2026 Perforaciones Gauna - Todos los derechos reservados.
</p>
</footer>
</body>
</html>

