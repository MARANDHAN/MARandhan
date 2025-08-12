<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Maa Randhan - Food Delivery</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f8f8f8;
      color: #333;
    }
    header {
      background-color: #ff5722;
      color: white;
      text-align: center;
      padding: 20px;
      font-size: 24px;
    }
    .menu {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      padding: 20px;
    }
    .item {
      background-color: white;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      margin: 10px;
      padding: 15px;
      width: 200px;
      text-align: center;
    }
    button {
      background-color: #4CAF50;
      color: white;
      padding: 8px 12px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background-color: #45a049;
    }
    footer {
      text-align: center;
      padding: 15px;
      background-color: #ff5722;
      color: white;
      position: fixed;
      width: 100%;
      bottom: 0;
    }
  </style>
</head>
<body>

<header>
  🍽 Maa Randhan - Food Delivery<br>
  Home cooked, Hygienic, and Quality meals in Dhemaji Panchali<br>
  📞 6001465201, 9957066200
</header>

<div class="menu">
  <div class="item">
    <h3>Chicken Rice</h3>
    <p>₹80</p>
    <button onclick="order('Chicken Rice', 80)">Order</button>
  </div>
  <div class="item">
    <h3>Pork Rice</h3>
    <p>₹100</p>
    <button onclick="order('Pork Rice', 100)">Order</button>
  </div>
  <div class="item">
    <h3>Chicken Roti</h3>
    <p>₹80</p>
    <button onclick="order('Chicken Roti', 80)">Order</button>
  </div>
  <div class="item">
    <h3>Pork Roti</h3>
    <p>₹100</p>
    <button onclick="order('Pork Roti', 100)">Order</button>
  </div>
  <div class="item">
    <h3>Veg Biryani</h3>
    <p>₹100</p>
    <button onclick="order('Veg Biryani', 100)">Order</button>
  </div>
  <div class="item">
    <h3>Chicken Biryani</h3>
    <p>₹100</p>
    <button onclick="order('Chicken Biryani', 100)">Order</button>
  </div>
  <div class="item">
    <h3>Pork Dry Fry</h3>
    <p>₹100</p>
    <button onclick="order('Pork Dry Fry', 100)">Order</button>
  </div>
  <div class="item">
    <h3>Chicken Dry Fry</h3>
    <p>₹60</p>
    <button onclick="order('Chicken Dry Fry', 60)">Order</button>
  </div>
  <div class="item">
    <h3>Fish Curry</h3>
    <p>₹80</p>
    <button onclick="order('Fish Curry', 80)">Order</button>
  </div>
</div>

<footer>
  © 2025 Maa Randhan - Food Delivery. Dhemaji District Only.
</footer>

<script>
  function order(item, price) {
    const phoneNumber = "6001465201";
    const message = `Hello, I would like to order ${item} for ₹${price}.`;
    const whatsappURL = `https://wa.me/${phoneNumber}?text=${encodeURIComponent(message)}`;
    window.open(whatsappURL, "_blank");
  }
</script>

</body>
</html>
