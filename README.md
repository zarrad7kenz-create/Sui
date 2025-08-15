<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>T-shirt Store</title>
  <style>
    body {
      background-color: black;
      color: white;
      font-family: Arial, sans-serif;
      text-align: center;
      margin: 0;
      padding: 0;
    }
    header {
      padding: 20px 0;
    }
    header img {
      max-width: 200px;
    }
    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
      padding: 20px;
    }
    .product {
      background-color: black;
    }
    .product img {
      width: 100%;
      border-radius: 5px;
    }
    .product h3 {
      margin: 10px 0 5px;
    }
    .product p {
      margin: 0;
      color: #ccc;
    }
  </style>
</head>
<body>

  <header>
    <img src="logo.png" alt="Logo">
  </header>

  <section class="products">
    <div class="product">
      <img src="messi.jpg" alt="Messi T-shirt">
      <h3>Messi T-shirt</h3>
      <p>39.99 DT</p>
    </div>

    <div class="product">
      <img src="neymar.jpg" alt="Neymar T-shirt">
      <h3>Neymar T-shirt</h3>
      <p>39.99 DT</p>
    </div>

    <div class="product">
      <img src="pp.jpg" alt="PP T-shirt">
      <h3>PP T-shirt</h3>
      <p>39.99 DT</p>
    </div>

    <div class="product">
      <img src="ronaldo.jpg" alt="Ronaldo T-shirt">
      <h3>Ronaldo T-shirt</h3>
      <p>39.99 DT</p>
    </div>
  </section>

</body>
</html>
