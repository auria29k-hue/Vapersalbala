<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>VapersAlbala | Venta Online de Vapers</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
body{
    margin:0;
    font-family:Arial, Helvetica, sans-serif;
    background:#0b0b0b;
    color:#fff;
}
header{
    background:linear-gradient(90deg,#ff0055,#7a00ff);
    text-align:center;
    padding:25px;
}
header h1{margin:0;font-size:38px;}
header p{margin:5px 0 0;font-size:14px;}
nav{
    display:flex;
    justify-content:center;
    gap:30px;
    background:#111;
    padding:12px;
}
nav a{
    color:white;
    text-decoration:none;
    font-weight:bold;
}
nav a:hover{color:#ff0055;}
.hero{
    padding:70px 20px;
    text-align:center;
    background:url('https://images.unsplash.com/photo-1603899122069-89b4dc3c78b6') center/cover;
}
.hero h2{font-size:42px;}
.hero p{font-size:18px;}
.section{
    max-width:1200px;
    margin:auto;
    padding:60px 20px;
}
.products{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}
.product{
    background:#1a1a1a;
    padding:20px;
    border-radius:14px;
    text-align:center;
}
.product img{
    height:200px;
    width:100%;
    object-fit:contain;
}
.product h3{margin:15px 0 8px;}
.price{
    font-size:20px;
    color:#00ffcc;
    margin-bottom:12px;
}
.buttons{
    display:flex;
    gap:10px;
    justify-content:center;
}
.btn{
    padding:10px 15px;
    border-radius:25px;
    text-decoration:none;
    font-weight:bold;
    font-size:14px;
}
.buy{
    background:#ff0055;
    color:#fff;
}
.whatsapp{
    background:#25D366;
    color:#fff;
}
.bizum{
    background:#1f9d55;
    color:#fff;
}
footer{
    background:#111;
    text-align:center;
    padding:20px;
    font-size:14px;
}
.age{
    background:#000;
    color:#ff0055;
    text-align:center;
    padding:10px;
    font-weight:bold;
}
</style>
</head>

<body>

<div class="age">
⚠️ Venta exclusiva para mayores de 18 años
</div>

<header>
<h1>VapersAlbala</h1>
<p>Compra online o pide por WhatsApp · Pago por Bizum</p>
</header>

<nav>
<a href="#home">Inicio</a>
<a href="#productos">Vapers</a>
<a href="#contacto">Contacto</a>
</nav>

<section class="hero" id="home">
<h2>Vapea sin límites</h2>
<p>Pedido rápido por WhatsApp y pago seguro por Bizum</p>
</section>

<section class="section" id="productos">
<h2>Nuestros Productos</h2>

<div class="products">

<div class="product">
<img src="https://via.placeholder.com/300x200">
<h3>Vaper Ice Blue</h3>
<p>6000 caladas · Hielo</p>
<div class="price">9,99€</div>
<div class="buttons">
<a href="https://wa.me/34646508410?text=Hola,%20quiero%20comprar%20el%20Vaper%20Ice%20Blue%20y%20pagar%20por%20Bizum" class="btn whatsapp">Pedir por WhatsApp</a>
</div>
</div>

<div class="product">
<img src="https://via.placeholder.com/300x200">
<h3>Vaper Mango Fresh</h3>
<p>8000 caladas · Mango</p>
<div class="price">12,99€</div>
<div class="buttons">
<a href="https://wa.me/34646508410?text=Hola,%20quiero%20comprar%20el%20Vaper%20Mango%20Fresh%20y%20pagar%20por%20Bizum" class="btn whatsapp">Pedir por WhatsApp</a>
</div>
</div>

</div>
</section>

<section class="section" id="contacto">
<h2>Contacto</h2>
<p>📲 WhatsApp: 646 508 410</p>
<p>💳 Pago por Bizum</p>
</section>

<footer>
© 2026 VapersAlbala · Todos los derechos reservados
</footer>

</body>
<div id="ageModal" style="
position:fixed;
top:0;left:0;
width:100%;height:100%;
background:#000;
display:flex;
align-items:center;
justify-content:center;
z-index:9999;
">

<div style="
background:#111;
padding:30px;
border-radius:15px;
text-align:center;
max-width:400px;
">
<h2 style="color:#ff0055;">Contenido para adultos</h2>
<p>Debes ser mayor de 18 años para acceder a VapersAlbala</p>

<button onclick="acceptAge()" style="
background:#25D366;
border:none;
padding:12px 25px;
border-radius:25px;
font-weight:bold;
cursor:pointer;
margin:10px;
">Soy mayor de 18</button>

<button onclick="denyAge()" style="
background:#ff0055;
border:none;
padding:12px 25px;
border-radius:25px;
font-weight:bold;
cursor:pointer;
margin:10px;
">Salir</button>
</div>
</div>

<script>
function acceptAge(){
    localStorage.setItem("ageVerified","true");
    document.getElementById("ageModal").style.display="none";
}
function denyAge(){
    window.location.href="https://www.google.com";
}
if(localStorage.getItem("ageVerified")==="true"){
    document.getElementById("ageModal").style.display="none";
}
</script>
</html>
