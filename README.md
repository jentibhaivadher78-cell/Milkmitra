# Milkmitra

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#176B43">
  <title>MILKMITRA - Dairy Marketplace</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f5f8f5;
      color: #183629;
    }
    header {
      background: #176B43;
      color: white;
      padding: 25px 20px;
      border-radius: 0 0 25px 25px;
    }
    header h1 { margin: 0; font-size: 28px; }
    header p { margin-bottom: 0; }
    main { padding: 20px; max-width: 600px; margin: auto; }
    .card {
      background: white;
      padding: 18px;
      margin: 14px 0;
      border-radius: 16px;
      box-shadow: 0 3px 12px #0000000c;
    }
    .role {
      display: flex;
      align-items: center;
      gap: 14px;
    }
    .emoji { font-size: 32px; }
    button {
      background: #176B43;
      color: white;
      border: none;
      border-radius: 10px;
      padding: 12px 18px;
      font-size: 15px;
      cursor: pointer;
    }
    .role button { margin-left: auto; }
    .brand {
      background: #e6f3e9;
      padding: 20px;
      border-radius: 16px;
      text-align: center;
    }
    input {
      width: 100%;
      padding: 13px;
      border: 1px solid #ccc;
      border-radius: 9px;
      margin: 10px 0;
      font-size: 16px;
    }
    #result { display: none; }
  </style>
</head>
<body>

<header>
  <h1>🥛 MILKMITRA</h1>
  <p>Fresh Milk. Trusted Connections.</p>
</header>

<main>
  <section class="brand">
    <h2>Welcome to MILKMITRA</h2>
    <p>Buy Milk. Sell Milk. Build Your Dairy Brand.</p>
  </section>

  <h2>Choose Your Account</h2>

  <div class="card role">
    <span class="emoji">🛒</span>
    <div>
      <b>Customer</b>
      <p>Buy fresh milk</p>
    </div>
    <button onclick="openPage('Customer')">Enter</button>
  </div>

  <div class="card role">
    <span class="emoji">🐄</span>
    <div>
      <b>Milk Seller</b>
      <p>Sell your milk online</p>
    </div>
    <button onclick="openPage('Seller')">Enter</button>
  </div>

  <div class="card role">
    <span class="emoji">🛵</span>
    <div>
      <b>Delivery Partner</b>
      <p>Deliver milk orders</p>
    </div>
    <button onclick="openPage('Delivery Partner')">Enter</button>
  </div>

  <div class="card role">
    <span class="emoji">⚙️</span>
    <div>
      <b>Admin</b>
      <p>Manage marketplace</p>
    </div>
    <button onclick="openPage('Admin')">Enter</button>
  </div>

  <section id="result" class="card">
    <h2 id="heading"></h2>
    <p id="description"></p>
    <button onclick="createBrand()">Create Your Dairy Brand</button>
    <div id="brandForm" style="display:none">
      <h3>Build Your Brand</h3>
      <input id="brandName" placeholder="Enter dairy brand name">
      <input id="milkType" placeholder="Milk type: Cow / Buffalo">
      <button onclick="saveBrand()">Preview Brand</button>
    </div>
    <p id="preview"></p>
    <button onclick="goBack()">Back to Home</button>
  </section>
</main>

<script>
  let currentRole = "";

  function openPage(role) {
    currentRole = role;
    document.getElementById("result").style.display = "block";
    document.getElementById("heading").textContent = role;
    document.getElementById("description").textContent =
      "Welcome to your MILKMITRA " + role + " section.";
    document.getElementById("brandForm").style.display = "none";
    document.getElementById("preview").textContent = "";
    document.getElementById("result").scrollIntoView();
  }

  function createBrand() {
    if (currentRole !== "Seller") {
      alert("Brand creation is available for sellers.");
      return;
    }
    document.getElementById("brandForm").style.display = "block";
  }

  function saveBrand() {
    const name = document.getElementById("brandName").value.trim();
    const milk = document.getElementById("milkType").value.trim();

    if (!name || !milk) {
      alert("Please enter brand name and milk type.");
      return;
    }

    document.getElementById("preview").textContent =
      "🥛 " + name + " | " + milk + " | MILKMITRA";
  }

  function goBack() {
    document.getElementById("result").style.display = "none";
    window.scrollTo(0, 0);
  }
</script>

</body>
</html>
