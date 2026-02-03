<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shoe Haven - Premium Shoes Online</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f4f4f4;
        }
        header {
            background-color: #333;
            color: white;
            padding: 1rem;
            text-align: center;
        }
        nav a {
            color: white;
            margin: 0 1rem;
            text-decoration: none;
        }
        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1rem;
            padding: 2rem;
        }
        .product {
            background: white;
            padding: 1rem;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            text-align: center;
        }
        .product img {
            max-width: 100%;
            height: auto;
        }
        .add-to-cart {
            background: #28a745;
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            cursor: pointer;
            border-radius: 4px;
        }
        .add-to-cart:hover {
            background: #218838;
        }
        #cart {
            padding: 2rem;
            background: white;
            margin: 2rem;
            border-radius: 8px;
            display: none;
        }
        footer {
            text-align: center;
            padding: 1rem;
            background: #333;
            color: white;
        }
    </style>
</head>
<body>
    <header>
        <h1>Shoe Haven</h1>
        <nav>
            <a href="#home">Home</a>
            <a href="#products">Products</a>
            <a href="#cart">Cart (<span id="cart-count">0</span>)</a>
        </nav>
    </header>

    <section id="home">
        <h2>Welcome to Shoe Haven</h2>
        <p>Discover the latest trends in footwear. Comfort, style, and quality guaranteed.</p>
    </section>

    <section id="products">
        <h2>Our Shoes</h2>
        <div class="product-grid">
            <div class="product" data-id="1" data-name="Running Sneakers" data-price="89.99">
                <img src="https://via.placeholder.com/200x150?text=Running+Sneakers" alt="Running Sneakers">
                <h3>Running Sneakers</h3>
                <p>$89.99</p>
                <button class="add-to-cart">Add to Cart</button>
            </div>
            <div class="product" data-id="2" data-name="Casual Loafers" data-price="59.99">
                <img src="https://via.placeholder.com/200x150?text=Casual+Loafers" alt="Casual Loafers">
                <h3>Casual Loafers</h3>
                <p>$59.99</p>
                <button class="add-to-cart">Add to Cart</button>
            </div>
            <div class="product" data-id="3" data-name="High Heels" data-price="119.99">
                <img src="https://via.placeholder.com/200x150?text=High+Heels" alt="High Heels">
                <h3>High Heels</h3>
                <p>$119.99</p>
                <button class="add-to-cart">Add to Cart</button>
            </div>
            <!-- Add more products as needed -->
        </div>
    </section>

    <section id="cart">
        <h2>Your Cart</h2>
        <ul id="cart-items"></ul>
        <p>Total: $<span id="cart-total">0.00</span></p>
        <button id="checkout">Checkout</button>
    </section>

    <footer>
        <p>&copy; 2023 Shoe Haven. All rights reserved.</p>
    </footer>

    <script>
        let cart = [];
        let cartCount = 0;
        let cartTotal = 0;

        document.querySelectorAll('.add-to-cart').forEach(button => {
            button.addEventListener('click', () => {
                const product = button.parentElement;
                const id = product.dataset.id;
                const name = product.dataset.name;
                const price = parseFloat(product.dataset.price);

                cart.push({ id, name, price });
                cartCount++;
                cartTotal += price;

                document.getElementById('cart-count').textContent = cartCount;
                updateCartDisplay();
            });
        });

        function updateCartDisplay() {
            const cartItems = document.getElementById('cart-items');
            cartItems.innerHTML = '';
            cart.forEach(item => {
                const li = document.createElement('li');
                li.textContent = `${item.name} - $${item.price}`;
                cartItems.appendChild(li);
            });
            document.getElementById('cart-total').textContent = cartTotal.toFixed(2);
            document.getElementById('cart').style.display = 'block';
        }

        document.getElementById('checkout').addEventListener('click', () => {
            alert('Checkout functionality not implemented. Integrate with a payment gateway like Stripe.');
        });
    </script>
</body>
</html>
