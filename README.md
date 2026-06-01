<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Trading Journal</title>

<style>
body{
    font-family:Arial,sans-serif;
    background:#111827;
    color:white;
    margin:0;
    padding:20px;
}

.container{
    max-width:1000px;
    margin:auto;
}

.card{
    background:#1f2937;
    padding:20px;
    border-radius:12px;
    margin-bottom:20px;
}

input,select{
    width:100%;
    padding:10px;
    margin-top:5px;
    margin-bottom:15px;
    border:none;
    border-radius:8px;
}

button{
    background:#22c55e;
    color:white;
    border:none;
    padding:12px 20px;
    border-radius:8px;
    cursor:pointer;
}

table{
    width:100%;
    border-collapse:collapse;
}

th,td{
    padding:12px;
    text-align:left;
    border-bottom:1px solid #374151;
}

.green{
    color:#22c55e;
}

.red{
    color:#ef4444;
}

.stats{
    display:flex;
    gap:20px;
    flex-wrap:wrap;
}

.stat{
    flex:1;
    min-width:200px;
    background:#1f2937;
    padding:20px;
    border-radius:12px;
}
</style>
</head>
<body>

<div class="container">

<h1>📈 Trading Journal</h1>

<div class="stats">
<div class="stat">
<h3>Total P&L</h3>
<h2 id="totalPnL">£0</h2>
</div>

<div class="stat">
<h3>Win Rate</h3>
<h2 id="winRate">0%</h2>
</div>

<div class="stat">
<h3>Total Trades</h3>
<h2 id="tradeCount">0</h2>
</div>
</div>

<div class="card">
<h2>Add Trade</h2>

<label>Symbol</label>
<input id="symbol">

<label>Side</label>
<select id="side">
<option>LONG</option>
<option>SHORT</option>
</select>

<label>Entry Price</label>
<input type="number" id="entry">

<label>Exit Price</label>
<input type="number" id="exit">

<label>Quantity</label>
<input type="number" id="qty">

<button onclick="addTrade()">Save Trade</button>
</div>

<div class="card">
<h2>Trade History</h2>

<table>
<thead>
<tr>
<th>Symbol</th>
<th>Side</th>
<th>P&L</th>
</tr>
</thead>
<tbody id="trades"></tbody>
</table>
</div>

</div>

<script>

let trades = JSON.parse(localStorage.getItem("trades")) || [];

render();

function addTrade(){

let symbol = document.getElementById("symbol").value;
let side = document.getElementById("side").value;
let entry = Number(document.getElementById("entry").value);
let exit = Number(document.getElementById("exit").value);
let qty = Number(document.getElementById("qty").value);

let pnl =
side === "LONG"
? (exit - entry) * qty
: (entry - exit) * qty;

trades.push({
symbol,
side,
pnl
});

localStorage.setItem(
"trades",
JSON.stringify(trades)
);

render();
}

function render(){

let tbody = document.getElementById("trades");

tbody.innerHTML = "";

let totalPnL = 0;
let wins = 0;

trades.forEach(t=>{

totalPnL += t.pnl;

if(t.pnl > 0) wins++;

tbody.innerHTML += `
<tr>
<td>${t.symbol}</td>
<td>${t.side}</td>
<td class="${t.pnl >=0 ? 'green':'red'}">
£${t.pnl.toFixed(2)}
</td>
</tr>
`;
});

document.getElementById("tradeCount")
.innerText = trades.length;

document.getElementById("totalPnL")
.innerText = "£" + totalPnL.toFixed(2);

document.getElementById("winRate")
.innerText =
trades.length
? ((wins/trades.length)*100).toFixed(1)+"%"
: "0%";
}
</script>

</body>
</html>
