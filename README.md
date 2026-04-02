<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Bazar Good Shop</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 font-sans">

<!-- NAVBAR -->
<nav class="bg-green-600 text-white p-4 flex justify-between sticky top-0">
  <h1 class="font-bold text-xl">Bazar Good Shop</h1>
  <div class="space-x-4 text-sm">
    <a href="#inicio">Inicio</a>
    <a href="#productos">Tienda</a>
    <a href="#ofertas">Ofertas</a>
    <a href="#galeria">Galería</a>
    <a href="#blog">Blog</a>
    <a href="#faq">FAQ</a>
    <a href="#contacto">Contacto</a>
  </div>
</nav>

<!-- HERO -->
<section id="inicio" class="p-16 text-center bg-white shadow">
  <h2 class="text-5xl font-bold mb-4">Tu bazar de confianza en Málaga</h2>
  <p class="text-gray-600 mb-6">Miles de productos al mejor precio ⭐ 4,5 (1,1 mil reseñas)</p>
  <a href="#productos" class="bg-green-600 text-white px-10 py-3 rounded-xl">Comprar ahora</a>
</section>

<!-- PRODUCTOS -->
<section id="productos" class="p-10">
  <h2 class="text-3xl font-bold text-center mb-8">Tienda</h2>
  <div class="grid grid-cols-1 md:grid-cols-4 gap-6">

    <div class="bg-white p-5 rounded-2xl shadow">
      <h3 class="font-bold">Hogar</h3>
      <p>Desde 2€</p>
      <button class="mt-2 bg-green-500 text-white px-3 py-1 rounded">Ver</button>
    </div>

    <div class="bg-white p-5 rounded-2xl shadow">
      <h3 class="font-bold">Papelería</h3>
      <p>Desde 1€</p>
      <button class="mt-2 bg-green-500 text-white px-3 py-1 rounded">Ver</button>
    </div>

    <div class="bg-white p-5 rounded-2xl shadow">
      <h3 class="font-bold">Regalos</h3>
      <p>Desde 3€</p>
      <button class="mt-2 bg-green-500 text-white px-3 py-1 rounded">Ver</button>
    </div>

    <div class="bg-white p-5 rounded-2xl shadow">
      <h3 class="font-bold">Juguetes</h3>
      <p>Desde 5€</p>
      <button class="mt-2 bg-green-500 text-white px-3 py-1 rounded">Ver</button>
    </div>

  </div>
</section>

<!-- OFERTAS -->
<section id="ofertas" class="bg-green-50 p-12">
  <h2 class="text-3xl font-bold text-center mb-8">🔥 Ofertas del mes</h2>
  <div class="grid md:grid-cols-3 gap-6">
    <div class="bg-white p-6 rounded-xl shadow">Descuento 20% hogar</div>
    <div class="bg-white p-6 rounded-xl shadow">Papelería desde 1€</div>
    <div class="bg-white p-6 rounded-xl shadow">2x1 en juguetes</div>
  </div>
</section>

<!-- GALERIA -->
<section id="galeria" class="p-12">
  <h2 class="text-3xl font-bold text-center mb-8">Galería</h2>
  <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
    <div class="bg-gray-300 h-32 rounded-xl"></div>
    <div class="bg-gray-300 h-32 rounded-xl"></div>
    <div class="bg-gray-300 h-32 rounded-xl"></div>
    <div class="bg-gray-300 h-32 rounded-xl"></div>
  </div>
</section>

<!-- BLOG -->
<section id="blog" class="bg-white p-12">
  <h2 class="text-3xl font-bold text-center mb-8">Consejos y novedades</h2>
  <div class="grid md:grid-cols-3 gap-6">
    <div class="p-4 shadow rounded-xl">Cómo ahorrar en casa</div>
    <div class="p-4 shadow rounded-xl">Ideas de regalos baratos</div>
    <div class="p-4 shadow rounded-xl">Top productos del mes</div>
  </div>
</section>

<!-- TESTIMONIOS -->
<section class="p-12">
  <h2 class="text-3xl font-bold text-center mb-8">Opiniones</h2>
  <div class="grid md:grid-cols-3 gap-6">
    <div class="bg-white p-4 rounded shadow">"Muy barato y buena calidad"</div>
    <div class="bg-white p-4 rounded shadow">"Siempre compro aquí"</div>
    <div class="bg-white p-4 rounded shadow">"Recomendado 100%"</div>
  </div>
</section>

<!-- FAQ -->
<section id="faq" class="p-12 bg-gray-50">
  <h2 class="text-3xl font-bold text-center mb-8">FAQ</h2>
  <div class="max-w-2xl mx-auto space-y-4">
    <div class="bg-white p-4 rounded">¿Horario? Todos los días</div>
    <div class="bg-white p-4 rounded">¿Pagos? Efectivo y tarjeta</div>
  </div>
</section>

<!-- NEWSLETTER -->
<section class="bg-green-600 text-white p-12 text-center">
  <h2 class="text-2xl font-bold mb-4">Recibe ofertas</h2>
  <input type="email" placeholder="Tu email" class="p-2 rounded text-black">
  <button class="ml-2 bg-black px-4 py-2 rounded">Suscribirse</button>
</section>

<!-- CONTACTO -->
<section id="contacto" class="bg-white p-12 text-center">
  <h2 class="text-3xl font-bold mb-4">Contacto</h2>
  <p>📍 Av. Jorge Luis Borges, 22, Teatinos-Universidad, Málaga</p>
  <p>📞 952 65 79 54</p>
  <p>🕒 Abierto · Cierre: 21:30</p>

  <a href="https://wa.me/34952657954" class="bg-green-500 text-white px-6 py-2 rounded-xl mt-3 inline-block">WhatsApp</a>

  <div class="mt-6">
    <iframe class="w-full h-64 rounded-xl" src="https://maps.google.com/maps?q=Av.%20Jorge%20Luis%20Borges%2022%20Malaga&t=&z=15&ie=UTF8&iwloc=&output=embed"></iframe>
  </div>
</section>

<!-- FOOTER -->
<footer class="bg-gray-900 text-white text-center p-6">
  <p>© 2026 Bazar Good Shop</p>
  <p class="text-sm">Web profesional para atraer clientes</p>
</footer>

</body>
</html>
