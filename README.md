# BrokenBrakes-2
this is part 2

<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Broken Brakes 3D — Shop</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101b2b;color:white;font-family:Arial;text-align:center}
header{padding:18px;background:#172b43}
h1{color:#ffc928}
.panel{background:#1d3048;margin:15px;padding:18px;border-radius:15px}
button{padding:13px;margin:6px;border:0;border-radius:12px;background:#ffc928;font-weight:bold}
.car{font-size:55px}
</style>
</head>
<body>
<header>
<h1>🚗 BROKEN BRAKES 3D</h1>
<h2>🛒 МАГАЗИН PART 2</h2>
</header>

<div class="panel">
<h2>💰 Монети: <span id="coins">0</span></h2>
</div>

<div class="panel">
<h2>🚘 МАШИНИ</h2>
<div class="car">🏎️</div>
<button onclick="buy('Sportcar',1000)">Спорткар — 1000 💰</button>
<button onclick="buy('Supercar',2500)">Суперкар — 2500 💰</button>
<button onclick="buy('Hypercar',5000)">Гіперкар — 5000 💰</button>
</div>

<div class="panel">
<h2>⚡ ПОКРАЩЕННЯ</h2>
<button onclick="buy('Turbo',500)">Турбо — 500 💰</button>
<button onclick="buy('Magnet',750)">Магніт — 750 💰</button>
<button onclick="buy('DoubleCoins',1500)">Подвійні монети — 1500 💰</button>
</div>

<div class="panel">
<h2>🎁 БОНУС</h2>
<button onclick="bonus()">Отримати 300 монет</button>
</div>

<div class="panel">
<h2>🏆 МОЇ ПОКУПКИ</h2>
<p id="inventory">Поки порожньо</p>
</div>

<script>
let coins=Number(localStorage.getItem('coins')||5000);
let items=JSON.parse(localStorage.getItem('shopItems')||'[]');
function save(){
 localStorage.setItem('coins',coins);
 localStorage.setItem('shopItems',JSON.stringify(items));
 render();
}
function buy(name,price){
 if(items.includes(name)){alert('Вже куплено!');return;}
 if(coins<price){alert('Не вистачає монет!');return;}
 coins-=price;items.push(name);save();
 alert('Куплено: '+name+'!');
}
function bonus(){
 let today=new Date().toDateString();
 if(localStorage.getItem('shopBonus')===today){alert('Бонус уже отримано!');return;}
 localStorage.setItem('shopBonus',today);
 coins+=300;save();
}
function render(){
 document.getElementById('coins').textContent=coins;
 document.getElementById('inventory').textContent=items.join(', ')||'Поки порожньо';
}
render();
</script>
</body>
</html>
