<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Future PC</title>

<style>
body {
  margin: 0;
  font-family: Arial;
  background: #0d0d0d;
  color: white;
}

header {
  display: flex;
  justify-content: space-between;
  padding: 15px;
  background: black;
  box-shadow: 0 0 10px cyan;
}

nav a {
  margin: 0 10px;
  color: cyan;
  cursor: pointer;
}

.section {
  display: none;
  padding: 20px;
}

.active {
  display: block;
}

.products {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.card {
  background: #111;
  padding: 15px;
  border-radius: 10px;
  box-shadow: 0 0 10px cyan;
  transition: 0.3s;
}

.card:hover {
  transform: scale(1.05);
}

button {
  background: cyan;
  border: none;
  padding: 8px;
  cursor: pointer;
}

.cart {
  position: fixed;
  top: 20px;
  right: 20px;
  background: black;
  padding: 10px;
  border: 1px solid cyan;
}
</style>
</head>

<body>

<header>
  <h2>Future PC</h2>
  <nav>
    <a onclick="showPage('home')">Home</a>
    <a onclick="showPage('products')">Products</a>
    <a onclick="showPage('checkout')">Checkout</a>
  </nav>
</header>

<div class="cart">
🛒 <span id="count">0</span> | 💰 $<span id="total">0</span>
</div>

<!-- HOME -->
<div id="home" class="section active">
  <h1>Welcome to Future PC 🔥</h1>
  <p>Best Gaming Setup</p>
</div>

<!-- PRODUCTS -->
<div id="products" class="section">
  <div class="products">

    <div class="card">
      <h3>Gaming PC RTX</h3>
      <p>$1200</p>
      <button onclick="addToCart('PC',1200)">Add</button>
    </div>

    <div class="card">
      <h3>Keyboard RGB</h3>
      <p>$100</p>
      <button onclick="addToCart('Keyboard',100)">Add</button>
    </div>

    <div class="card">
      <h3>Mouse Gaming</h3>
      <p>$50</p>
      <button onclick="addToCart('Mouse',50)">Add</button>
    </div>

  </div>
</div>

<!-- CHECKOUT -->
<div id="checkout" class="section">
  <h2>Your Cart</h2>
  <ul id="cartItems"></ul>
  <h3>Total: $<span id="checkoutTotal">0</span></h3>
  <button onclick="pay()">Pay Now 💳</button>
</div>

<script>
let cart = JSON.parse(localStorage.getItem("cart")) || [];

function saveCart() {
  localStorage.setItem("cart", JSON.stringify(cart));
}

function updateCart() {
  let count = cart.length;
  let total = cart.reduce((sum, item) => sum + item.price, 0);

  document.getElementById("count").innerText = count;
  document.getElementById("total").innerText = total;
  document.getElementById("checkoutTotal").innerText = total;

  let list = document.getElementById("cartItems");
  list.innerHTML = "";

  cart.forEach((item, index) => {
    let li = document.createElement("li");
    li.innerHTML = `${item.name} - $${item.price} 
    <button onclick="removeItem(${index})">❌</button>`;
    list.appendChild(li);
  });
}

function addToCart(name, price) {
  cart.push({name, price});
  saveCart();
  updateCart();
}

function removeItem(index) {
  cart.splice(index, 1);
  saveCart();
  updateCart();
}

function showPage(id) {
  document.querySelectorAll(".section").forEach(s => s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
}

function pay() {
  alert("Payment Successful ✅");
  cart = [];
  saveCart();
  updateCart();
}

updateCart();
</script>

</body>
</html>
