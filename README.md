<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Accesorios Apple | Tu Marca</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #f5f5f5;
      color: #222;
    }
    header {
      background: #000;
      color: #fff;
      padding: 20px;
      text-align: center;
    }
    header p { opacity: 0.8; }
    .container {
      padding: 20px;
      max-width: 1000px;
      margin: auto;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 20px;
    }
    .card {
      background: #fff;
      border-radius: 10px;
      padding: 15px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.1);
      text-align: center;
    }
    .card img {
      width: 100%;
      border-radius: 8px;
    }
    .card h3 { margin: 10px 0 5px; }
    .price { font-weight: bold; margin: 5px 0; }
    .btn {
      display: inline-block;
      margin-top: 10px;
      padding: 10px 15px;
      background: #000;
      color: #fff;
      text-decoration: none;
      border-radius: 6px;
    }
    footer {
      text-align: center;
      padding: 20px;
      background: #eaeaea;
      margin-top: 40px;
      font-size: 14px;
    }
  </style>
</head>
<body>

<header>
  <h1>Tu Marca</h1>
  <p>Cargadores, AirPods y accesorios premium</p>
</header>

<div class="container">
  <h2>Productos</h2>
  <div class="products">

    <div class="card">
      <img src="https://via.placeholder.com/300x200" alt="Cargador iPhone">
      <h3>Cargador iPhone</h3>
      <p class="price">$XX.XXX</p>
      <a class="btn" href="https://wa.me/5491111111111" target="_blank">Comprar</a>
    </div>

    <div class="card">
      <img src="https://via.placeholder.com/300x200" alt="AirPods">
      <h3>AirPods</h3>
      <p class="price">$XX.XXX</p>
      <a class="btn" href="https://wa.me/5491111111111" target="_blank">Comprar</a>
    </div>

    <div class="card">
      <img src="https://via.placeholder.com/300x200" alt="Cable Lightning">
      <h3>Cable Lightning</h3>
      <p class="price">$XX.XXX</p>
      <a class="btn" href="https://wa.me/5491111111111" target="_blank">Comprar</a>
    </div>

  </div>
</div>

<footer>
  <p>Contacto por WhatsApp | Entregas a coordinar</p>
</footer>

</body>
</html>
