<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Zapatería Ilustrada — Paso Firme</title>
  <style>
    :root{--bg:#0b1220;--card:#0f1724;--accent:#ff7a2d;--muted:#9fb2c8;--glass:rgba(255,255,255,0.03)}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,Arial;color:#eaf6ff;background:linear-gradient(180deg,#071223 0%,#082640 100%);min-height:100vh}
    header{display:flex;align-items:center;justify-content:space-between;padding:18px;gap:12px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:56px;height:56px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#ffc69b);display:flex;align-items:center;justify-content:center;font-weight:800;color:#081823}
    h1{margin:0;font-size:18px}
    main{padding:18px;display:grid;grid-template-columns:1fr 320px;gap:18px}
    .catalog{display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:14px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:12px;border-radius:12px;box-shadow:0 6px 18px rgba(2,6,23,0.5);display:flex;flex-direction:column;align-items:stretch}
    .art{height:160px;display:flex;align-items:center;justify-content:center}
    .title{font-weight:700;margin:8px 0 4px}
    .desc{font-size:13px;color:var(--muted);margin:0}
    .price{font-weight:800;color:var(--accent);margin-top:8px}
    .actions{display:flex;gap:8px;margin-top:10px}
    button{cursor:pointer;border:0;padding:8px 12px;border-radius:10px}
    .btn-primary{background:var(--accent);color:#081823;font-weight:800}
    .btn-ghost{background:transparent;border:1px solid rgba(255,255,255,0.04);color:#dff0ff}

    aside.cart{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));padding:14px;border-radius:12px;position:sticky;top:18px;height:max-content}
    .cart h3{margin:0 0 8px}
    .cart-list{display:flex;flex-direction:column;gap:10px;max-height:55vh;overflow:auto;padding-right:6px}
    .cart-item{display:flex;gap:8px;align-items:center}
    .cart-item svg{width:56px;height:48px}
    .cart-footer{display:flex;justify-content:space-between;align-items:center;margin-top:12px}
    .empty{color:var(--muted);font-size:14px}

    /* modal */
    .modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:rgba(0,0,0,0.6);z-index:40}
    .modal.open{display:flex}
    .modal-card{background:#071226;padding:16px;border-radius:12px;max-width:760px;width:94%}
    .modal-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    .close{background:transparent;border:0;color:var(--muted)}

    footer{padding:18px;text-align:center;color:var(--muted)}

    @media (max-width:900px){main{grid-template-columns:1fr} aside.cart{position:relative;top:auto}}
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">PF</div>
      <div>
        <h1>Zapatería Ilustrada — Paso Firme</h1>
        <div style="font-size:12px;color:var(--muted)">Ilustraciones SVG generadas — catálogo demo</div>
      </div>
    </div>
    <div>
      <button class="btn-ghost" id="clearCart">Vaciar carrito</button>
    </div>
  </header>

  <main>
    <section>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px">
        <h2 style="margin:0">Productos</h2>
        <div style="color:var(--muted)">Selecciona y agrega al carrito</div>
      </div>

      <div class="catalog" id="catalog"></div>
    </section>

    <aside class="cart">
      <h3>Carrito <span id="cartCount">(0)</span></h3>
      <div class="cart-list" id="cartList">
        <div class="empty">Tu carrito está vacío</div>
      </div>
      <div class="cart-footer">
        <div style="font-weight:800">Total: $<span id="grandTotal">0.00</span></div>
        <button class="btn-primary" id="checkout">Pagar</button>
      </div>
    </aside>
  </main>

  <div class="modal" id="modal">
    <div class="modal-card">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
        <h3 id="modalTitle">Detalle del producto</h3>
        <button class="close" id="closeModal">Cerrar ✕</button>
      </div>
      <div class="modal-grid">
        <div id="modalArt"></div>
        <div>
          <p id="modalDesc" style="color:var(--muted)"></p>
          <div style="margin-top:12px;font-weight:800;font-size:20px" id="modalPrice"></div>
          <div style="margin-top:12px;display:flex;gap:8px">
            <label>Talla</label>
            <select id="modalSize">
              <option>6</option><option>7</option><option>8</option><option>9</option><option>10</option>
            </select>
            <button class="btn-primary" id="modalAdd">Agregar</button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <footer>Demo interactiva — puedes pedirme que la personalice o que te entregue el archivo listo para descargar.</footer>

  <script>
    // Productos con ilustraciones SVG embebidas (generadas aquí)
    const products = [
      {id:1,name:'Runner Breeze',cat:'Deportiva',price:89.99,desc:'Ligera y acolchada para correr.',art: (size=180)=> svgRunner(size,'#0b74ff','#0b1f3a')},
      {id:2,name:'Urban Slip',cat:'Casual',price:59.50,desc:'Casual, fácil de poner, diseño urbano.',art: (size=180)=> svgSlip(size,'#ffffff','#c7cfd6')},
      {id:3,name:'Oxford Prime',cat:'Formal',price:129.00,desc:'Clásico y elegante, cuero pulido.',art: (size=180)=> svgFormal(size,'#0d0d0d','#6b0b0b')},
      {id:4,name:'Trail Ridge',cat:'Deportiva',price:99.00,desc:'Agarre y resistencia para senderos.',art: (size=180)=> svgTrail(size,'#1b6a2e','#06311a')},
      {id:5,name:'Street Runner',cat:'Casual',price:74.25,desc:'Estilo urbano con amortiguación.',art: (size=180)=> svgRunner(size,'#ff6b6b','#3a0b0b')},
      {id:6,name:'Loafer Soft',cat:'Casual',price:49.90,desc:'Cómodo y práctico para diario.',art: (size=180)=> svgSlip(size,'#b588ff','#3b2a5a')}
    ];

    // Render catálogo
    const catalog = document.getElementById('catalog');
    products.forEach(p=>{
      const card = document.createElement('div'); card.className='card';
      const artWrap = document.createElement('div'); artWrap.className='art'; artWrap.innerHTML = p.art(160);
      card.appendChild(artWrap);
      const title = document.createElement('div'); title.className='title'; title.textContent = p.name; card.appendChild(title);
      const desc = document.createElement('p'); desc.className='desc'; desc.textContent = p.desc; card.appendChild(desc);
      const price = document.createElement('div'); price.className='price'; price.textContent = '$'+p.price.toFixed(2); card.appendChild(price);
      const actions = document.createElement('div'); actions.className='actions';
      const view = document.createElement('button'); view.className='btn-ghost'; view.textContent='Ver'; view.onclick = ()=>openModal(p);
      const add = document.createElement('button'); add.className='btn-primary'; add.textContent='Agregar'; add.onclick = ()=>addToCart({id:p.id,name:p.name,price:p.price,art:p.art(48)});
      actions.appendChild(view); actions.appendChild(add); card.appendChild(actions);
      catalog.appendChild(card);
    });

    // Carrito
    let cart = [];
    const cartList = document.getElementById('cartList');
    const grandTotal = document.getElementById('grandTotal');
    const cartCount = document.getElementById('cartCount');

    function addToCart(item){
      const found = cart.find(c=>c.id===item.id && c.size===item.size);
      if(found) found.qty += 1; else cart.push({ ...item, qty:1, size: item.size || '-' });
      renderCart();
    }

    function renderCart(){
      cartList.innerHTML='';
      if(cart.length===0){ cartList.innerHTML = '<div class="empty">Tu carrito está vacío</div>'; grandTotal.textContent='0.00'; cartCount.textContent='(0)'; return; }
      let total=0; cart.forEach((c,idx)=>{
        total += c.price * c.qty;
        const node = document.createElement('div'); node.className='cart-item';
        node.innerHTML = `<div style=\"width:56px\">${c.art}</div><div style=\"flex:1\"><div style=\"font-weight:700\">${c.name}</div><div style=\"font-size:13px;color:var(--muted)\">$${c.price.toFixed(2)} x ${c.qty}</div></div><div style=\"display:flex;flex-direction:column;gap:6px\"><button class=\"btn-ghost\" onclick=\"changeQty(${idx},1)\">+</button><button class=\"btn-ghost\" onclick=\"changeQty(${idx},-1)\">-</button></div>`;
        cartList.appendChild(node);
      });
      grandTotal.textContent = total.toFixed(2);
      cartCount.textContent = `(${cart.reduce((s,i)=>s+i.qty,0)})`;
    }

    function changeQty(idx,delta){
      cart[idx].qty += delta;
      if(cart[idx].qty<=0) cart.splice(idx,1);
      renderCart();
    }

    document.getElementById('clearCart').addEventListener('click', ()=>{cart=[];renderCart();});
    document.getElementById('checkout').addEventListener('click', ()=>{
      if(cart.length===0){alert('El carrito está vacío');return;} let s='Resumen de pedido:\n'; cart.forEach(c=> s += `${c.name} x${c.qty} - $${(c.price*c.qty).toFixed(2)}\n`); s += `Total: $${grandTotal.textContent}`; alert(s);
    });

    // Modal
    const modal = document.getElementById('modal');
    const modalTitle = document.getElementById('modalTitle');
    const modalArt = document.getElementById('modalArt');
    const modalDesc = document.getElementById('modalDesc');
    const modalPrice = document.getElementById('modalPrice');
    const modalSize = document.getElementById('modalSize');
    const modalAdd = document.getElementById('modalAdd');
    let modalProduct = null;

    function openModal(p){
      modalProduct = p;
      modalTitle.textContent = p.name;
      modalArt.innerHTML = p.art(300);
      modalDesc.textContent = p.desc;
      modalPrice.textContent = '$'+p.price.toFixed(2);
      modal.classList.add('open');
    }
    document.getElementById('closeModal').addEventListener('click', ()=> modal.classList.remove('open'));
    modalAdd.addEventListener('click', ()=>{
      if(!modalProduct) return; addToCart({id:modalProduct.id,name:modalProduct.name,price:modalProduct.price,art:modalProduct.art(48),size:modalSize.value}); modal.classList.remove('open');
    });

    // Simple SVG generators (stylized shoe illustrations)
    function svgRunner(size,accent,sole){
      return `
        <svg width="${size}" height="${Math.round(size*0.6)}" viewBox="0 0 300 180" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="g1" x1="0" x2="1"><stop offset="0" stop-color="${accent}" stop-opacity="0.95"/><stop offset="1" stop-color="#ffffff" stop-opacity="0.1"/></linearGradient>
          </defs>
          <rect width="100%" height="100%" rx="12" fill="transparent"/>
          <g transform="translate(10,20)">
            <path d="M10 80 Q60 20 150 30 Q240 40 280 70 L260 90 Q200 110 120 100 Q40 95 10 80 Z" fill="url(#g1)" stroke="#031726" stroke-width="2"/>
            <path d="M20 95 Q80 120 240 100" fill="none" stroke="${sole}" stroke-width="18" stroke-linecap="round"/>
            <circle cx="80" cy="110" r="10" fill="#fff" opacity="0.15"/>
          </g>
        </svg>
      `;
    }
    function svgSlip(size,body,accent){
      return `
        <svg width="${size}" height="${Math.round(size*0.55)}" viewBox="0 0 300 160" xmlns="http://www.w3.org/2000/svg">
          <rect width="100%" height="100%" rx="12" fill="transparent"/>
          <g transform="translate(12,18)">
            <path d="M5 80 Q80 30 200 40 Q260 45 280 70 L260 86 Q200 106 90 96 Q20 90 5 80 Z" fill="${body}" stroke="#061426" stroke-opacity="0.6"/>
            <rect x="40" y="40" width="120" height="28" rx="8" fill="${accent}" opacity="0.08"/>
            <ellipse cx="220" cy="98" rx="44" ry="14" fill="#0c1b27" opacity="0.6"/>
          </g>
        </svg>
      `;
    }
    function svgFormal(size,body,accent){
      return `
        <svg width="${size}" height="${Math.round(size*0.5)}" viewBox="0 0 300 140" xmlns="http://www.w3.org/2000/svg">
          <rect width="100%" height="100%" rx="12" fill="transparent"/>
          <g transform="translate(8,18)">
            <path d="M10 70 Q80 10 170 20 Q240 28 280 60 L260 78 Q210 96 130 86 Q50 78 10 70 Z" fill="${body}" stroke="#000" stroke-width="1.5"/>
            <path d="M40 58 L140 58" stroke="#222" stroke-width="2"/>
            <ellipse cx="220" cy="92" rx="46" ry="12" fill="#0a0a0a" opacity="0.7"/>
          </g>
        </svg>
      `;
    }
    function svgTrail(size,body,accent){
      return `
        <svg width="${size}" height="${Math.round(size*0.6)}" viewBox="0 0 300 180" xmlns="http://www.w3.org/2000/svg">
          <rect width="100%" height="100%" rx="12" fill="transparent"/>
          <g transform="translate(10,20)">
            <path d="M12 86 Q70 20 150 30 Q230 40 272 76 L254 102 Q200 122 120 112 Q50 100 12 86 Z" fill="${body}" stroke="#021617" stroke-width="2"/>
            <path d="M18 106 Q90 136 240 110" stroke="#000" stroke-width="20" stroke-linecap="round"/>
          </g>
        </svg>
      `;
    }

    // Inicial render
    renderCart();
  </script>
</body>
</html>
