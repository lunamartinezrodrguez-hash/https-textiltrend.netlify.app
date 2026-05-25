<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>TextilTrend - Ropa Casual Moderna</title>

  <!-- CSS -->
  <link rel="stylesheet" href="styles.css"/>

  <!-- Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"/>
</head>
<body>

  <!-- HEADER -->
  <header class="header">
    <div class="logo">
      <i class="fa-solid fa-shirt"></i>
      <h2>TextilTrend</h2>
    </div>

    <nav class="navbar">
      <a href="#home">Inicio</a>
      <a href="#shop">Tienda</a>
      <a href="#categories">Categorías</a>
      <a href="#offers">Ofertas</a>
      <a href="#contact">Contacto</a>
    </nav>

    <div class="header-icons">
      <div class="search-box">
        <input type="text" id="searchInput" placeholder="Buscar productos..." />
      </div>

      <div class="cart-icon" id="cartBtn">
        <i class="fa-solid fa-cart-shopping"></i>
        <span id="cartCount">0</span>
      </div>
    </div>
  </header>

  <!-- HERO -->
  <section class="hero" id="home">
    <div class="hero-content">
      <h1>Moda Casual Colombiana</h1>
      <p>
        Descubre las nuevas tendencias en ropa moderna, cómoda y auténtica.
      </p>
      <button class="btn" onclick="scrollToProducts()">
        Comprar Ahora
      </button>
    </div>
  </section>

  <!-- CATEGORIES -->
  <section class="categories" id="categories">
    <h2 class="section-title">Categorías Destacadas</h2>

    <div class="categories-container">
      <div class="category-card">
        <i class="fa-solid fa-shirt"></i>
        <h3>Camisetas</h3>
      </div>

      <div class="category-card">
        <i class="fa-solid fa-person-dress"></i>
        <h3>Vestidos</h3>
      </div>

      <div class="category-card">
        <i class="fa-solid fa-user"></i>
        <h3>Chaquetas</h3>
      </div>

      <div class="category-card">
        <i class="fa-solid fa-socks"></i>
        <h3>Accesorios</h3>
      </div>
    </div>
  </section>

  <!-- FILTERS -->
  <section class="filters-section" id="shop">
    <h2 class="section-title">Nuestra Tienda</h2>

    <div class="filters">
      <select id="categoryFilter">
        <option value="all">Todas las categorías</option>
        <option value="Camisetas">Camisetas</option>
        <option value="Chaquetas">Chaquetas</option>
        <option value="Pantalones">Pantalones</option>
        <option value="Vestidos">Vestidos</option>
      </select>

      <select id="priceFilter">
        <option value="all">Todos los precios</option>
        <option value="50000">Menos de $50.000</option>
        <option value="100000">Menos de $100.000</option>
        <option value="150000">Menos de $150.000</option>
      </select>
    </div>
  </section>

  <!-- PRODUCTS -->
  <section class="products-section">
    <div class="products-grid" id="productsGrid"></div>
  </section>

  <!-- PRODUCT MODAL -->
  <div class="product-modal" id="productModal">
    <div class="modal-content">
      <span class="close-modal" id="closeModal">&times;</span>

      <div class="modal-body" id="modalBody"></div>
    </div>
  </div>

  <!-- CART -->
  <div class="cart-sidebar" id="cartSidebar">
    <div class="cart-header">
      <h2>Carrito</h2>
      <button id="closeCart">X</button>
    </div>

    <div id="cartItems"></div>

    <div class="cart-footer">
      <h3>Total: <span id="cartTotal">$0</span></h3>
      <button class="btn checkout-btn" id="checkoutBtn">
        Finalizar Compra
      </button>
    </div>
  </div>

  <!-- CHECKOUT -->
  <section class="checkout-section" id="checkoutSection">
    <div class="checkout-container">
      <h2>Checkout</h2>

      <form id="checkoutForm">

        <input type="text" placeholder="Nombre completo" required />
        <input type="email" placeholder="Correo electrónico" required />
        <input type="text" placeholder="Dirección de envío" required />

        <h3>Método de Pago</h3>

        <div class="payment-options">

          <label>
            <input type="radio" name="payment" required />
            Visa / Mastercard / Amex
          </label>

          <label>
            <input type="radio" name="payment" />
            PSE - Bancolombia
          </label>

          <label>
            <input type="radio" name="payment" />
            PSE - Nequi
          </label>

          <label>
            <input type="radio" name="payment" />
            PSE - Davivienda
          </label>

          <label>
            <input type="radio" name="payment" />
            PSE - Banco de Bogotá
          </label>

          <label>
            <input type="radio" name="payment" />
            Mercado Pago / PayPal
          </label>

          <label>
            <input type="radio" name="payment" />
            Transferencia Bancaria
          </label>

        </div>

        <button type="submit" class="btn">
          Pagar Ahora
        </button>
      </form>

      <div id="paymentMessage"></div>
    </div>
  </section>

  <!-- OFFERS -->
  <section class="offers" id="offers">
    <div class="offer-card">
      <h2>🔥 Ofertas Especiales</h2>
      <p>Hasta 40% OFF en productos seleccionados.</p>
    </div>
  </section>

  <!-- NEWSLETTER -->
  <section class="newsletter">
    <h2>Suscríbete a nuestro Newsletter</h2>

    <form id="newsletterForm">
      <input type="email" id="newsletterEmail" placeholder="Ingresa tu correo" required />
      <button type="submit" class="btn">
        Suscribirme
      </button>
    </form>

    <p id="newsletterMessage"></p>
  </section>

  <!-- CHATBOT -->
  <div class="chatbot-container">
    <div class="chatbot-header" id="chatbotToggle">
      💬 Ayuda
    </div>

    <div class="chatbot-body" id="chatbotBody">
      <div class="chat-messages" id="chatMessages">
        <div class="bot-message">
          ¡Hola! 👋 Soy el asistente de TextilTrend.
        </div>
      </div>

      <input
        type="text"
        id="chatInput"
        placeholder="Escribe tu pregunta..."
      />
    </div>
  </div>

  <!-- FOOTER -->
  <footer class="footer" id="contact">
    <div class="footer-container">

      <div>
        <h3>TextilTrend</h3>
        <p>Moda casual moderna hecha en Colombia.</p>
      </div>

      <div>
        <h3>Contacto</h3>
        <p>Email: contacto@textiltrend.com</p>
        <p>Tel: +57 300 000 0000</p>
      </div>

      <div>
        <h3>Síguenos</h3>

        <div class="socials">
          <i class="fa-brands fa-instagram"></i>
          <i class="fa-brands fa-facebook"></i>
          <i class="fa-brands fa-tiktok"></i>
        </div>
      </div>

    </div>

    <p class="copyright">
      © 2026 TextilTrend - Todos los derechos reservados.
    </p>
  </footer>

  <!-- JS -->
  <script src="script.js"></script>

</body>
</html>
