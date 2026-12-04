<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pavan Milk Dairy - Kadapa | Fresh Dairy Products</title>
    <meta name="description" content="Pavan Milk Dairy - Fresh milk, curd, ghee and butter delivered to your doorstep in Kadapa, AP">
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        :root {
            --primary: #1b5e20;
            --primary-dark: #0d3b12;
            --secondary: #4caf50;
            --accent: #ff9800;
            --light: #e8f5e9;
            --white: #ffffff;
            --gray: #f5f5f5;
            --text: #212121;
        }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: var(--gray); color: var(--text); line-height: 1.6; }
        .container { max-width: 1200px; margin: 0 auto; padding: 0 15px; }

        /* Header */
        header { background: var(--white); padding: 15px 0; border-bottom: 3px solid var(--primary); position: sticky; top: 0; z-index: 100; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        .logo-banner { text-align: center; margin-bottom: 10px; }
        .logo-banner img { max-width: 200px; height: auto; }
        .banner-img { width: 100%; max-height: 200px; object-fit: cover; border-radius: 8px; display: block; margin: 0 auto; }
        .shop-title { text-align: center; font-size: 1.5rem; color: var(--primary); font-weight: bold; margin: 5px 0; }
        .shop-tagline { text-align: center; font-size: 0.9rem; color: #666; margin-bottom: 10px; }

        nav { background: var(--primary); }
        nav ul { list-style: none; display: flex; justify-content: center; flex-wrap: wrap; }
        nav ul li { margin: 0; }
        nav ul li a { display: block; padding: 12px 20px; color: var(--white); text-decoration: none; font-weight: 600; border-bottom: 3px solid transparent; }
        nav ul li a:hover { background: rgba(255,255,255,0.1); border-bottom-color: var(--accent); }

        /* Hero */
        .hero { background: linear-gradient(135deg, var(--primary), var(--secondary)); color: white; padding: 40px 20px; text-align: center; border-radius: 0 0 30px 30px; margin-bottom: 30px; }
        .hero h1 { font-size: 2rem; margin-bottom: 10px; }
        .hero p { font-size: 1.1rem; opacity: 0.9; }

        /* Categories */
        .categories { display: flex; justify-content: center; gap: 10px; margin-bottom: 25px; flex-wrap: wrap; }
        .cat-btn { padding: 10px 25px; border: 2px solid var(--primary); background: var(--white); color: var(--primary); border-radius: 25px; cursor: pointer; font-weight: 600; transition: all 0.3s; }
        .cat-btn.active { background: var(--primary); color: var(--white); }
        .cat-btn:hover:not(.active) { background: var(--light); }

        /* Products */
        .products-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 20px; padding-bottom: 50px; }
        .product-card { background: var(--white); border-radius: 12px; padding: 20px; box-shadow: 0 3px 10px rgba(0,0,0,0.08); text-align: center; border: 1px solid #eee; }
        .product-img { width: 100%; height: 200px; background: var(--light); border-radius: 8px; margin-bottom: 15px; display: flex; align-items: center; justify-content: center; font-size: 0.9rem; color: #888; font-weight: 600; overflow: hidden; position: relative; }
        .product-img img { width: 100%; height: 100%; object-fit: cover; display: none; }
        .product-img.placeholder { display: flex; flex-direction: column; }
        .product-card h3 { font-size: 1.1rem; margin-bottom: 8px; color: var(--primary); }
        .product-brand { font-size: 0.85rem; color: #666; margin-bottom: 10px; }
        .sizes { display: flex; justify-content: center; gap: 8px; margin-bottom: 15px; flex-wrap: wrap; }
        .size-btn { padding: 6px 12px; border: 1px solid #ddd; background: var(--white); border-radius: 6px; cursor: pointer; font-size: 0.85rem; transition: all 0.2s; white-space: nowrap; }
        .size-btn.selected { background: var(--primary); color: var(--white); border-color: var(--primary); }
        .price { font-size: 1.2rem; font-weight: bold; color: var(--primary-dark); margin-bottom: 15px; }
        .qty-control { display: flex; align-items: center; justify-content: center; gap: 10px; margin-bottom: 15px; }
        .qty-control button { width: 35px; height: 35px; background: var(--primary); color: white; border: none; border-radius: 6px; cursor: pointer; font-weight: bold; }
        .qty-control span { font-weight: bold; min-width: 20px; text-align: center; font-size: 1.1rem; }
        .add-btn { width: 100%; padding: 12px; background: var(--secondary); color: white; border: none; border-radius: 8px; font-weight: bold; cursor: pointer; font-size: 1rem; }
        .add-btn:hover { background: #45a049; }
        .add-btn:disabled { background: #ccc; cursor: not-allowed; }

        /* Cart */
        .cart-section { background: var(--white); padding: 25px; border-radius: 12px; box-shadow: 0 3px 15px rgba(0,0,0,0.1); margin-bottom: 30px; }
        .cart-section h2 { color: var(--primary); margin-bottom: 20px; font-size: 1.4rem; }
        .cart-items { max-height: 300px; overflow-y: auto; margin-bottom: 20px; border-bottom: 1px solid #eee; padding-bottom: 15px; }
        .cart-item { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-bottom: 1px solid #f0f0f0; font-size: 0.95rem; }
        .cart-item-remove { color: #d32f2f; cursor: pointer; font-weight: bold; }
        .cart-total { display: flex; justify-content: space-between; font-size: 1.2rem; font-weight: bold; margin: 20px 0; color: var(--primary-dark); }

        /* Checkout Form */
        .checkout-form { background: var(--light); padding: 25px; border-radius: 12px; margin-bottom: 30px; }
        .checkout-form h2 { color: var(--primary); margin-bottom: 20px; }
        .form-group { margin-bottom: 18px; }
        .form-group label { display: block; margin-bottom: 6px; font-weight: 600; color: var(--text); }
        .form-group input, .form-group select, .form-group textarea { width: 100%; padding: 12px; border: 1px solid #ccc; border-radius: 6px; font-size: 1rem; }
        .form-group textarea { rows: 3; resize: vertical; }
        .payment-options { display: flex; gap: 15px; margin-top: 10px; }
        .payment-option { flex: 1; border: 2px solid #ddd; padding: 15px; border-radius: 8px; text-align: center; cursor: pointer; transition: all 0.2s; }
        .payment-option.selected { border-color: var(--primary); background: var(--light); }
        .payment-option input { display: none; }
        .upi-display { margin-top: 15px; padding: 15px; background: var(--white); border-radius: 8px; text-align: center; border: 1px dashed var(--primary); }
        .upi-id { font-weight: bold; color: var(--primary); font-size: 1.1rem; word-break: break-all; }

        /* Order Button */
        .order-btn { width: 100%; padding: 18px; background: var(--accent); color: white; border: none; border-radius: 8px; font-size: 1.2rem; font-weight: bold; cursor: pointer; display: flex; justify-content: center; align-items: center; gap: 10px; margin-bottom: 30px; }
        .order-btn:hover { background: #f57c00; }

        /* Footer */
        footer { background: var(--primary-dark); color: var(--white); padding: 40px 20px; text-align: center; }
        .footer-content { max-width: 1200px; margin: 0 auto; }
        .footer-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 30px; margin-bottom: 30px; }
        .footer-div h3 { color: var(--accent); margin-bottom: 15px; font-size: 1.1rem; }
        .footer-div p { margin-bottom: 8px; font-size: 0.95rem; opacity: 0.9; }
        .whatsapp-float { position: fixed; bottom: 30px; right: 30px; background: #25d366; color: white; width: 60px; height: 60px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 1.5rem; text-decoration: none; box-shadow: 0 4px 10px rgba(0,0,0,0.2); z-index: 1000; animation: pulse 2s infinite; }
        @keyframes pulse { 0% { transform: scale(1); } 50% { transform: scale(1.05); } 100% { transform: scale(1); } }

        .empty-cart { text-align: center; color: #888; padding: 20px; }

        @media (max-width: 768px) {
            .hero h1 { font-size: 1.5rem; }
            nav ul { flex-direction: column; align-items: center; }
            nav ul li { margin: 5px 0; width: 100%; text-align: center; }
            nav ul li a { width: 100%; }
        }
    </style>
</head>
<body>

<header>
    <div class="container">
        <div class="logo-banner">
            <!-- Mee logo file ni 'logo.png' ga save chesi ade folder lo pettaru -->
            <img src="logo.png" alt="Pavan Milk Dairy Logo" onerror="this.style.display='none'; document.getElementById('logo-text').style.display='block';">
            <div id="logo-text" style="display:none; font-size:1.5rem; font-weight:bold; color:var(--primary);">Pavan Milk Dairy</div>
        </div>
        <!-- Mee banner file ni 'banner.png' ga save chesi ade folder lo pettaru -->
        <img src="banner.png" alt="Pavan Milk Dairy Banner" class="banner-img" onerror="this.style.display='none';">
        <div class="shop-title">Pavan Milk Dairy</div>
        <div class="shop-tagline">Fresh Dairy Products Delivered to Your Doorstep in Kadapa</div>

        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#products">Products</a></li>
                <li><a href="#order">Order Now</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </div>
</header>

<section class="hero" id="home">
    <div class="container">
        <h1>Pure • Fresh • Healthy</h1>
        <p>Order dairy products online in Kadapa, AP. WhatsApp order with Cash on Delivery or UPI.</p>
    </div>
</section>

<section id="products">
    <div class="container">
        <div class="categories">
            <button class="cat-btn active" onclick="filterCategory('all', this)">All</button>
            <button class="cat-btn" onclick="filterCategory('brand-milk', this)">Brand Milk</button>
            <button class="cat-btn" onclick="filterCategory('local-milk', this)">Local Milk</button>
            <button class="cat-btn" onclick="filterCategory('curd', this)">Curd</button>
            <button class="cat-btn" onclick="filterCategory('ghee-butter', this)">Ghee & Butter</button>
        </div>

        <div class="products-grid" id="products-grid"></div>
    </div>
</section>

<section class="cart-section" id="order">
    <div class="container">
        <h2>𛀙 Your Order</h2>
        <div class="cart-items" id="cart-items">
            <div class="empty-cart">Your cart is empty. Add some products!</div>
        </div>
        <div class="cart-total">
            <span>Total:</span>
            <span id="cart-total">₹0</span>
        </div>

        <div class="checkout-form">
            <h2>Delivery Details</h2>
            <div class="form-group">
                <label>Your Name *</label>
                <input type="text" id="cust-name" placeholder="Enter your name">
            </div>
            <div class="form-group">
                <label>Phone Number *</label>
                <input type="tel" id="cust-phone" placeholder="e.g. 9876543210">
            </div>
            <div class="form-group">
                <label>Delivery Address (Kadapa only) *</label>
                <textarea id="cust-address" placeholder="Raja Reddy Street, Kadapa..."></textarea>
            </div>
            <div class="form-group">
                <label>Delivery Time</label>
                <select id="delivery-time">
                    <option value="Tomorrow Morning (6 AM - 9 AM)">Tomorrow Morning (6 AM - 9 AM)</option>
                    <option value="Tomorrow Evening (5 PM - 7 PM)">Tomorrow Evening (5 PM - 7 PM)</option>
                    <option value="Day After Tomorrow">Day After Tomorrow</option>
                </select>
            </div>
            <div class="form-group">
                <label>Payment Method *</label>
                <div class="payment-options">
                    <div class="payment-option selected" onclick="selectPayment(this, 'COD')" data-payment="COD">
                        <input type="radio" name="payment" value="COD" checked>
                        Cash on Delivery
                    </div>
                    <div class="payment-option" onclick="selectPayment(this, 'UPI')" data-payment="UPI">
                        <input type="radio" name="payment" value="UPI">
                        UPI / Online
                    </div>
                </div>
                <div class="upi-display" id="upi-info" style="display:none;">
                    💳 Scan UPI QR or Pay to:<br>
                    <span class="upi-id" id="upi-id">pavanmilkdairy@upi</span>
                </div>
            </div>
        </div>

        <button class="order-btn" onclick="sendWhatsAppOrder()">
            📱 Send Order via WhatsApp
        </button>
    </div>
</section>

<footer id="contact">
    <div class="container footer-content">
        <div class="footer-grid">
            <div class="footer-div">
                <h3>📍 Our Shop</h3>
                <p>Pavan Milk Dairy</p>
                <p>Raja Reddy Street, Kadapa</p>
                <p>Andhra Pradesh - 516001</p>
                <p>Delivery: Kadapa Area Only</p>
            </div>
            <div class="footer-div">
                <h3>📞 Contact</h3>
                <p>Phone/WhatsApp: 8522802935</p>
                <p>UPI ID: pavanmilkdairy@upi</p>
                <p>Payment: Cash on Delivery / UPI</p>
            </div>
            <div class="footer-div">
                <h3>🕐 Timings</h3>
                <p>Morning: 6:00 AM - 10:00 AM</p>
                <p>Evening: 5:00 PM - 8:00 PM</p>
                <p>Open 7 Days a Week</p>
            </div>
        </div>
        <p style="opacity: 0.7; font-size: 0.85rem;">© 2026 Pavan Milk Dairy. Designed for Kadapa customers.</p>
    </div>
</footer>

<a href="https://wa.me/918522802935" class="whatsapp-float" target="_blank">💬</a>

<script>
    // ==================== EDIT PRICES & PRODUCTS HERE ====================
    const products = [
        // Brand Milk
        { id: 1, name: "Dodla Full Cream Milk", brand: "Dodla", category: "brand-milk", image: "dodla-full-cream.jpg", sizes: [{ size: "1 Litre", price: 66 }, { size: "500 ml", price: 34 }] },
        { id: 2, name: "Dodla Toned Milk", brand: "Dodla", category: "brand-milk", image: "dodla-toned.jpg", sizes: [{ size: "1 Litre", price: 56 }, { size: "500 ml", price: 29 }] },
        { id: 3, name: "Gayatri Full Cream Milk", brand: "Gayatri", category: "brand-milk", image: "gayatri-full-cream.jpg", sizes: [{ size: "1 Litre", price: 66 }, { size: "500 ml", price: 34 }] },
        { id: 4, name: "Gayatri Toned Milk", brand: "Gayatri", category: "brand-milk", image: "gayatri-toned.jpg", sizes: [{ size: "1 Litre", price: 56 }, { size: "500 ml", price: 29 }] },
        { id: 5, name: "Heritage Milk", brand: "Heritage", category: "brand-milk", image: "heritage-milk.jpg", sizes: [{ size: "1 Litre", price: 64 }, { size: "500 ml", price: 33 }] },

        // Local Milk
        { id: 6, name: "Local Cow Milk", brand: "Local Farm", category: "local-milk", image: "cow-milk.jpg", sizes: [{ size: "1 Litre", price: 55 }, { size: "500 ml", price: 29 }] },
        { id: 7, name: "Local Buffalo Milk", brand: "Local Farm", category: "local-milk", image: "buffalo-milk.jpg", sizes: [{ size: "1 Litre", price: 65 }, { size: "500 ml", price: 34 }] },

        // Curd
        { id: 8, name: "Branded Curd", brand: "Dodla/Gayatri", category: "curd", image: "branded-curd.jpg", sizes: [{ size: "500 g", price: 35 }, { size: "1 kg", price: 65 }] },
        { id: 9, name: "Local Homemade Curd", brand: "Local", category: "curd", image: "local-curd.jpg", sizes: [{ size: "500 g", price: 30 }, { size: "1 kg", price: 55 }] },

        // Ghee & Butter
        { id: 10, name: "Pure Ghee", brand: "Local Homemade", category: "ghee-butter", image: "ghee.jpg", sizes: [{ size: "500 g", price: 350 }, { size: "1 Litre", price: 680 }] },
        { id: 11, name: "Homemade Butter", brand: "Local Homemade", category: "ghee-butter", image: "butter.jpg", sizes: [{ size: "500 g", price: 280 }, { size: "1 kg", price: 540 }] },
    ];
    // =====================================================================

    const WHATSAPP_NUMBER = "918522802935";
    const SHOP_NAME = "Pavan Milk Dairy";
    const SHOP_ADDRESS = "Raja Reddy Street, Kadapa, AP - 516001";
    const UPI_ID = "pavanmilkdairy@upi";

    let cart = {};
    let selectedPayment = 'COD';

    const productsGrid = document.getElementById('products-grid');
    const cartItemsEl = document.getElementById('cart-items');
    const cartTotalEl = document.getElementById('cart-total');

    function renderProducts(filter = 'all') {
        productsGrid.innerHTML = '';

        const filtered = filter === 'all' ? products : products.filter(p => p.category === filter);

        filtered.forEach(product => {
            const defaultSize = product.sizes[0];

            const card = document.createElement('div');
            card.className = 'product-card';
            card.dataset.category = product.category;
            card.innerHTML = `
                <div class="product-img placeholder">
                    <span>📷 Add Image</span>
                    <img src="images/${product.image}" alt="${product.name}" onerror="this.style.display='none'; this.parentElement.querySelector('span').style.display='block';">
                </div>
                <div class="product-brand">${product.brand}</div>
                <h3>${product.name}</h3>
                <div class="sizes" id="sizes-${product.id}">
                    ${product.sizes.map((s, idx) => `
                        <button class="size-btn ${idx === 0 ? 'selected' : ''}" onclick="selectSize(${product.id}, '${s.size}', ${s.price})" data-size="${s.size}" data-price="${s.price}">
                            ${s.size} - ₹${s.price}
                        </button>
                    `).join('')}
                </div>
                <div class="price" id="price-${product.id}">₹${defaultSize.price}</div>
                <div class="qty-control">
                    <button onclick="changeQty(${product.id}, -1)">-</button>
                    <span id="qty-${product.id}">0</span>
                    <button onclick="changeQty(${product.id}, 1)">+</button>
                </div>
                <button class="add-btn" onclick="addToCart(${product.id})">Add to Cart</button>
            `;
            productsGrid.appendChild(card);
        });
    }

    window.selectSize = function(productId, size, price) {
        const sizeButtons = document.querySelectorAll(`#sizes-${productId} .size-btn`);
        sizeButtons.forEach(btn => {
            if (btn.dataset.size === size) {
                btn.classList.add('selected');
            } else {
                btn.classList.remove('selected');
            }
        });
        document.getElementById(`price-${productId}`).textContent = `₹${price}`;
    };

    window.changeQty = function(productId, delta) {
        const qtyEl = document.getElementById(`qty-${productId}`);
        let qty = parseInt(qtyEl.textContent) + delta;
        if (qty < 0) qty = 0;
        qtyEl.textContent = qty;
    };

    window.addToCart = function(productId) {
        const product = products.find(p => p.id === productId);
        const qty = parseInt(document.getElementById(`qty-${productId}`).textContent);
        const selectedBtn = document.querySelector(`#sizes-${productId} .size-btn.selected`);
        const size = selectedBtn ? selectedBtn.dataset.size : product.sizes[0].size;
        const price = parseInt(selectedBtn ? selectedBtn.dataset.price : product.sizes[0].price);

        if (qty === 0) {
            alert("Please select quantity");
            return;
        }

        const cartKey = `${productId}-${size}`;

        if (cart[cartKey]) {
            cart[cartKey].qty += qty;
        } else {
            cart[cartKey] = { ...product, size, price, qty };
        }

        document.getElementById(`qty-${productId}`).textContent = 0;
        renderCart();
    };

    window.removeFromCart = function(key) {
        delete cart[key];
        renderCart();
    };

    function renderCart() {
        cartItemsEl.innerHTML = '';
        let total = 0;
        let hasItems = false;

        Object.values(cart).forEach(item => {
            hasItems = true;
            total += item.price * item.qty;
            const itemEl = document.createElement('div');
            itemEl.className = 'cart-item';
            itemEl.innerHTML = `
                <div>
                    <strong>${item.name}</strong><br>
                    <small>${item.brand} • ${item.size}</small>
                </div>
                <div style="text-align: right;">
                    <div>₹${item.price * item.qty}</div>
                    <button class="cart-item-remove" onclick="removeFromCart('${item.id}-${item.size}')">Remove</button>
                </div>
            `;
            cartItemsEl.appendChild(itemEl);
        });

        if (!hasItems) {
            cartItemsEl.innerHTML = '<div class="empty-cart">Your cart is empty. Add some products!</div>';
        }
        cartTotalEl.textContent = `₹${total}`;
    }

    window.filterCategory = function(cat, btn) {
        document.querySelectorAll('.cat-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        renderProducts(cat);
    };

    window.selectPayment = function(elem, payment) {
        selectedPayment = payment;
        document.querySelectorAll('.payment-option').forEach(opt => {
            opt.classList.toggle('selected', opt.dataset.payment === payment);
        });
        const upiInfo = document.getElementById('upi-info');
        if (payment === 'UPI') {
            upiInfo.style.display = 'block';
            document.getElementById('upi-id').textContent = UPI_ID;
        } else {
            upiInfo.style.display = 'none';
        }
    };

    window.sendWhatsAppOrder = function() {
        const name = document.getElementById('cust-name').value.trim();
        const phone = document.getElementById('cust-phone').value.trim();
        const address = document.getElementById('cust-address').value.trim();
        const deliveryTime = document.getElementById('delivery-time').value;

        if (!name || !phone || !address) {
            alert("Please fill Name, Phone, and Address");
            return;
        }

        const items = Object.values(cart);
        if (items.length === 0) {
            alert("Your cart is empty!");
            return;
        }

        let msg = `🛒 *New Order - ${SHOP_NAME}*\n\n`;
        msg += `👤 *Customer:* ${name}\n`;
        msg += `📞 *Phone:* ${phone}\n`;
        msg += `📍 *Address:* ${address}\n`;
        msg += `🕐 *Delivery:* ${deliveryTime}\n`;
        msg += `💳 *Payment:* ${selectedPayment === 'UPI' ? 'UPI (' + UPI_ID + ')' : 'Cash on Delivery'}\n\n`;
        msg += `📦 *Items:*\n`;

        let total = 0;
        items.forEach(item => {
            msg += `• ${item.name} (${item.size}) × ${item.qty} = ₹${item.price * item.qty}\n`;
            total += item.price * item.qty;
        });

        msg += `\n💰 *Total: ₹${total}*\n\n`;
        msg += `Thank you! 🙏\n${SHOP_NAME}\n${SHOP_ADDRESS}`;

        const whatsappUrl = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`;
        window.open(whatsappUrl, '_blank');
    };

    // Initialize
    renderProducts();
</script>
</body>
</html>
