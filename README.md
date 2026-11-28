<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sainik Hotel and Family Restaurant - Digital Menu</title>
<style>
*{box-sizing:border-box;font-family:Arial,sans-serif}
body{margin:0;background:#FFF8ED;color:#222;padding-bottom:140px}
header{background:#8B0000;color:#fff;padding:18px 16px;text-align:center;position:sticky;top:0;z-index:10}
header h1{margin:0;font-size:22px}
header p{margin:4px 0 0;font-size:13px;opacity:.9}
.table-badge{background:#FFD700;color:#000;display:inline-block;padding:5px 12px;border-radius:20px;font-weight:bold;margin-top:8px;font-size:13px}
.tabs{display:flex;gap:10px;padding:12px}
.tabs button{flex:1;padding:12px;border:0;border-radius:12px;font-size:16px;font-weight:bold;cursor:pointer;background:#eee}
.tabs button.active{background:#0E7A3D;color:#fff}
.tabs button.nonveg.active{background:#8B0000}
.search{padding:0 12px}
.search input{width:100%;padding:12px;border-radius:10px;border:1px solid #ddd;font-size:15px}
.grid{padding:12px;display:grid;gap:12px}
.card{background:#fff;border-radius:14px;padding:14px;display:flex;justify-content:space-between;align-items:center;box-shadow:0 2px 8px rgba(0,0,0,.06)}
.card h3{margin:0;font-size:16px}
.card small{color:#666}
.price{font-weight:bold;color:#8B0000;font-size:16px;margin:4px 0}
.dot{width:10px;height:10px;border-radius:50%;display:inline-block}
.veg{background:green}.nonveg{background:#8B0000}
.qty{display:flex;align-items:center;gap:8px}
.qty button{width:32px;height:32px;border-radius:50%;border:1px solid #ddd;background:#fff;font-size:18px;cursor:pointer}
.add-btn{background:#FF6B00;color:#fff;border:0;padding:9px 16px;border-radius:20px;font-weight:bold;cursor:pointer}
.cart{position:fixed;bottom:0;left:0;right:0;background:#fff;border-top:1px solid #ddd;padding:12px 14px;box-shadow:0 -4px 15px rgba(0,0,0,.1)}
.cart-row{display:flex;justify-content:space-between;font-size:14px}
.cart-row b{font-size:16px}
.wa-btn{width:100%;background:#25D366;color:#fff;border:0;padding:14px;border-radius:12px;font-size:17px;font-weight:bold;margin-top:10px;cursor:pointer}
.clear{width:100%;background:transparent;border:0;color:#888;margin-top:6px;cursor:pointer}
.hidden{display:none}
</style>
</head>
<body>

<header>
<h1>🍽️ Sainik Hotel and Family Restaurant</h1>
<p>Handia, Prayagraj | Fresh & Tasty Food</p>
<div class="table-badge" id="tableBadge">🪑 Table: -</div>
</header>

<div class="tabs">
<button id="vegBtn" class="active" onclick="showCat('veg')">🥦 VEG</button>
<button id="nonvegBtn" class="nonveg" onclick="showCat('nonveg')">🍗 NON-VEG</button>
</div>

<div class="search"><input id="search" placeholder="Search - Paneer, Chicken, Biryani..." oninput="render()"></div>
<div class="grid" id="menu"></div>

<div class="cart">
<div class="cart-row"><span id="cartItems">Cart me kuch nahi hai</span><span id="cartTotal"><b>Total: ₹0</b></span></div>
<button class="wa-btn" onclick="orderWhatsApp()">🟢 Order on WhatsApp</button>
<button class="clear" onclick="clearCart()">Cart Clear Karein</button>
</div>

<script>
const WHATSAPP = "917067237775";
// QR link se table number lega - ?table=5
const params = new URLSearchParams(location.search);
const tableNo = params.get('table') || params.get('t') || '-';
document.getElementById('tableBadge').innerText = "🪑 Table No: " + tableNo;

const menu = [
 // VEG
 {id:1,cat:'veg',name:'Paneer Butter Masala',desc:'Creamy gravy, butter ke saath',price:180},
 {id:2,cat:'veg',name:'Paneer Do Pyaza',desc:'Onion, capsicum special',price:170},
 {id:3,cat:'veg',name:'Shahi Paneer',desc:'Kaju-tamatar gravy',price:190},
 {id:4,cat:'veg',name:'Dal Fry',desc:'Arhar dal, tadka',price:120},
 {id:5,cat:'veg',name:'Dal Tadka',desc:'Desi ghee tadka',price:140},
 {id:6,cat:'veg',name:'Mix Veg',desc:'Seasonal sabzi',price:140},
 {id:7,cat:'veg',name:'Aloo Gobi',desc:'Ghar jaisa swad',price:110},
 {id:8,cat:'veg',name:'Jeera Rice',desc:'Basmati, jeera tadka',price:120},
 {id:9,cat:'veg',name:'Veg Biryani',desc:'Raita ke saath',price:150},
 {id:10,cat:'veg',name:'Tawa Roti (2 pc)',desc:'Ghee wali',price:20},
 {id:11,cat:'veg',name:'Butter Naan',desc:'Tandoori',price:40},
 {id:12,cat:'veg',name:'Cold Drink',desc:'250ml',price:30},
 // NON-VEG
 {id:21,cat:'nonveg',name:'Chicken Curry',desc:'Desi style, gravy wala',price:220},
 {id:22,cat:'nonveg',name:'Butter Chicken',desc:'Creamy, famous',price:260},
 {id:23,cat:'nonveg',name:'Chicken Do Pyaza',desc:'Onion special',price:240},
 {id:24,cat:'nonveg',name:'Chicken Biryani',desc:'Raita + salad',price:200},
 {id:25,cat:'nonveg',name:'Mutton Curry',desc:'Desi mutton',price:320},
 {id:26,cat:'nonveg',name:'Mutton Biryani',desc:'Dum biryani',price:300},
 {id:27,cat:'nonveg',name:'Egg Curry',desc:'2 egg, gravy',price:130},
 {id:28,cat:'nonveg',name:'Chicken Tandoori (Half)',desc:'Tandoor, chutney',price:240},
 {id:29,cat:'nonveg',name:'Chicken Tikka',desc:'8 pc',price:220},
 {id:30,cat:'nonveg',name:'Fish Fry',desc:'Masala fish',price:250},
];

let currentCat = 'veg';
let cart = {}; // id -> qty

function showCat(cat){
 currentCat = cat;
 document.getElementById('vegBtn').classList.toggle('active', cat==='veg');
 document.getElementById('nonvegBtn').classList.toggle('active', cat==='nonveg');
 render();
}
function render(){
 const q = document.getElementById('search').value.toLowerCase();
 const list = menu.filter(m => m.cat===currentCat && m.name.toLowerCase().includes(q));
 document.getElementById('menu').innerHTML = list.map(m=>{
  const qty = cart[m.id]||0;
  const dot = m.cat==='veg' ? 'veg' : 'nonveg';
  const btn = qty===0
   ? `<button class="add-btn" onclick="add(${m.id})">ADD +</button>`
   : `<div class="qty"><button onclick="minus(${m.id})">-</button><b>${qty}</b><button onclick="add(${m.id})">+</button></div>`;
  return `<div class="card">
   <div><h3><span class="dot ${dot}"></span> ${m.name}</h3><small>${m.desc}</small><div class="price">₹${m.price}</div></div>
   <div>${btn}</div></div>`;
 }).join('') || '<p style="text-align:center;color:#888">Kuch nahi mila</p>';
 updateCart();
}
function add(id){ cart[id]=(cart[id]||0)+1; render(); }
function minus(id){ cart[id]--; if(cart[id]<=0) delete cart[id]; render(); }
function clearCart(){ cart={}; render(); }
function updateCart(){
 let total=0, count=0;
 for(let id in cart){ let item=menu.find(m=>m.id==id); total+=item.price*cart[id]; count+=cart[id]; }
 document.getElementById('cartItems').innerText = count===0 ? 'Cart me kuch nahi hai' : count + ' item selected';
 document.getElementById('cartTotal').innerHTML = `<b>Total: ₹${total}</b>`;
}
function orderWhatsApp(){
 if(Object.keys(cart).length===0){ alert('Pehle koi item ADD karo'); return; }
 let msg = `*NEW ORDER - SAINIK HOTEL*%0A`;
 msg += `🪑 *Table No:* ${tableNo}%0A`;
 msg += `----------------%0A`;
 let total=0;
 for(let id in cart){ let item=menu.find(m=>m.id==id); let amt=item.price*cart[id]; total+=amt; msg+=`• ${item.name} x ${cart[id]} = ₹${amt}%0A`; }
 msg += `----------------%0A*Total: ₹${total}*%0A%0AKripya order confirm karein.`;
 window.open(`https://wa.me/${WHATSAPP}?text=${msg}`, '_blank');
}
render();
</script>
</body>
</html> Sainik-hotel
Menu
