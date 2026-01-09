# FedEx-intc-courier-enterprise
intc-courier-enterprise 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>INTC Courier Delivery</title>

<style>
body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: #f4f6f8;
  color: #222;
}
header {
  background: #111;
  color: #fff;
  padding: 16px 24px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.logo {
  background: #e10600;
  padding: 10px 14px;
  font-weight: bold;
  border-radius: 6px;
}
nav a {
  color: #fff;
  margin-left: 15px;
  text-decoration: none;
}
.container {
  max-width: 1100px;
  margin: 30px auto;
  padding: 20px;
  background: #fff;
  border-radius: 10px;
}
input, select {
  padding: 10px;
  width: 100%;
  margin-top: 8px;
  margin-bottom: 12px;
}
button {
  background: #e10600;
  color: white;
  border: none;
  padding: 12px;
  cursor: pointer;
  border-radius: 6px;
}
.timeline {
  margin-top: 20px;
}
.step {
  padding: 10px;
  border-left: 4px solid #e10600;
  margin-bottom: 10px;
}
.map {
  background: #ddd;
  height: 250px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 20px;
  border-radius: 8px;
}
.hidden { display: none; }
footer {
  text-align: center;
  padding: 20px;
  color: #777;
}
</style>
</head>

<body>

<header>
  <div class="logo">INTC COURIER</div>
  <nav>
    <a href="#track">Track</a>
    <a href="#admin">Admin</a>
  </nav>
</header>

<div class="container" id="trackPage">
  <h2>Track Your Shipment</h2>
  <input id="trackInput" placeholder="Enter Tracking Number" />
  <button onclick="track()">Track</button>

  <div id="result" class="hidden">
    <h3>Shipment Details</h3>
    <p><strong>Tracking:</strong> <span id="tno"></span></p>
    <p><strong>Title:</strong> Concealed Location</p>
    <p><strong>Route:</strong> Italy → Florida</p>
    <p><strong>Receiver:</strong> Betty Miller Nash</p>
    <p><strong>ETA:</strong> <span id="eta"></span></p>

    <div class="timeline">
      <div class="step">📦 Shipment Created</div>
      <div class="step">🛃 Customs Clearance</div>
      <div class="step">✈ In Transit</div>
      <div class="step">🚚 Out for Delivery</div>
    </div>

    <div class="map">
      📍 Live GPS Map (Mapbox Ready)
    </div>
  </div>
</div>

<div class="container hidden" id="adminPage">
  <h2>Admin Login</h2>
  <input id="adminPass" type="password" placeholder="Admin Password" />
  <button onclick="login()">Login</button>

  <div id="adminPanel" class="hidden">
    <h3>Create Shipment</h3>
    <input id="receiver" placeholder="Receiver Name" />
    <input id="route" placeholder="Route" />
    <button onclick="createShipment()">Generate Tracking</button>

    <p><strong>New Tracking Number:</strong></p>
    <p id="newTrack"></p>
  </div>
</div>

<footer>
  © INTC Courier Delivery International
</footer>

<script>
const ADMIN_PASSWORD = "admin123";

function route() {
  document.getElementById("trackPage").classList.add("hidden");
  document.getElementById("adminPage").classList.add("hidden");

  if (location.hash === "#admin") {
    document.getElementById("adminPage").classList.remove("hidden");
  } else {
    document.getElementById("trackPage").classList.remove("hidden");
  }
}
window.onhashchange = route;
route();

function track() {
  const val = document.getElementById("trackInput").value;
  if (!val) return alert("Enter tracking number");
  document.getElementById("tno").innerText = val;
  document.getElementById("eta").innerText =
    new Date(Date.now() + 4 * 86400000).toDateString();
  document.getElementById("result").classList.remove("hidden");
}

function login() {
  if (document.getElementById("adminPass").value === ADMIN_PASSWORD) {
    document.getElementById("adminPanel").classList.remove("hidden");
  } else {
    alert("Wrong password");
  }
}

function createShipment() {
  const t = "INTC" + Math.random().toString(36).substring(2, 12).toUpperCase();
  document.getElementById("newTrack").innerText = t;
}
</script>

</body>
</html>

