<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Citadino - Tienda</title>
    <style>
        /* Carrusel */
        .carousel {
            position: relative;
            max-width: 100%;
            height: 400px;
            overflow: hidden;
        }
        .carousel-track {
            display: flex;
            transition: transform 0.5s ease-in-out;
        }
        .carousel-slide {
            min-width: 100%;
            height: 400px;
        }
        .carousel-slide img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        .carousel-btn {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            background: rgba(0,0,0,0.5);
            color: white;
            border: none;
            font-size: 2rem;
            cursor: pointer;
            padding: 10px;
            border-radius: 50%;
            z-index: 10;
        }
        .carousel-btn.prev {
            left: 15px;
        }
        .carousel-btn.next {
            right: 15px;
        }
        .carousel-indicators {
            position: absolute;
            bottom: 15px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 10px;
            z-index: 10;
        }
        .carousel-indicators .dot {
            width: 12px;
            height: 12px;
            background: white;
            border-radius: 50%;
            opacity: 0.5;
            cursor: pointer;
        }
        .carousel-indicators .dot.active {
            opacity: 1;
        }
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: #f5f5f5;
        }
        header {
            background: #000;
            color: #fff;
            padding: 15px;
            text-align: center;
            position: relative;
        }
        /* NAV más grande */
        nav {
            background: #111;
            padding: 20px;
            display: flex;
            justify-content: center;
            gap: 30px;
            font-size: 1.1rem;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            font-size: 1.1rem;
        }
        .container {
            padding: 20px;
        }
        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }
        .card {
            background: #fff;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            text-align: center;
        }
        .card img {
            max-width: 100%;
            height: 150px;
            object-fit: cover;
            border-radius: 10px;
        }
        .card button {
            margin-top: 10px;
            padding: 8px;
            background: #000;
            color: #fff;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        .offers {
            display: flex;
            gap: 20px;
            overflow: auto;
            margin-bottom: 30px;
        }
        .offer {
            background: #ffd700;
            padding: 20px;
            border-radius: 10px;
            flex: 0 0 250px;
        }
        /* FOOTER más grande */
        footer {
            background: #000;
            color: #fff;
            text-align: center;
            padding: 40px 20px;
            font-size: 1.2rem;
            margin-top: 20px;
        }

        /* --- CAMBIOS EN EL CARRITO --- */
        #cart-wrapper {
            position: fixed;
            right: 20px;
            top: 100px;
            z-index: 100;
            cursor: move;
        }
        #cart-icon {
            background: #000;
            color: #fff;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
            cursor: pointer;
            transition: all 0.3s ease;
            user-select: none;
        }
        #cart-icon:hover {
            background: #333;
            transform: scale(1.05);
        }
        #cart {
            display: none;
            position: absolute;
            right: 0;
            top: 70px;
            background: #fff;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
            width: 270px;
            cursor: default;
        }
        #cart.open {
            display: block;
        }
        #cart h3 {
            margin-top: 0;
        }
        #cart ul {
            list-style: none;
            padding: 0;
            margin: 0;
            max-height: 200px;
            overflow: auto;
        }
        #cart li {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 5px;
            font-size: 14px;
        }
        #cart li span {
            flex: 1;
        }
        #cart button {
            background: red;
            color: #fff;
            border: none;
            border-radius: 5px;
            padding: 2px 6px;
            cursor: pointer;
        }
        #cart .qty-btn {
            background: #000;
            padding: 2px 6px;
            margin: 0 3px;
        }
        /* Modal de Producto */
        #modal {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.7);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 999;
        }
        #modal-content {
            background: #fff;
            padding: 20px;
            border-radius: 10px;
            max-width: 500px;
            text-align: center;
        }
        #modal img {
            max-width: 100%;
            border-radius: 10px;
            margin-bottom: 10px;
        }
        #modal button {
            background: #000;
            color: #fff;
            padding: 8px 12px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 10px;
        }

        /* Estilos del Modal de Autenticación */
        #auth-modal {
            position: fixed; 
            top: 0; 
            left: 0; 
            width: 100%; 
            height: 100%; 
            background: rgba(0,0,0,0.8); 
            display: none; 
            justify-content: center; 
            align-items: center; 
            z-index: 1000;
        }
        #auth-content {
            background: #fff; 
            padding: 30px; 
            border-radius: 10px; 
            max-width: 400px; 
            width: 90%; 
            text-align: center;
            position: relative;
        }
        #auth-content input {
            width: 90%; 
            padding: 10px; 
            margin: 10px 0; 
            border: 1px solid #ccc; 
            border-radius: 5px;
        }
        #auth-content button[type="submit"] {
            width: 90%; 
            padding: 10px; 
            background: #000; 
            color: #fff; 
            border: none; 
            border-radius: 5px; 
            cursor: pointer; 
            margin-top: 10px;
        }
        #auth-content button:not([type="submit"]) {
            position: absolute; 
            top: 10px; 
            right: 10px; 
            background: none; 
            border: none; 
            font-size: 1.5rem; 
            cursor: pointer;
            color: #000;
        }

    </style>
</head>
<body>
    <header>
        <h1>Citadino - Tienda Online</h1>
        <div style="position: absolute; top: 15px; right: 20px; display: flex; align-items: center; gap: 10px;">
            <span id="user-greeting" style="color: #fff; display: none; font-size: 1rem;"></span>
            <button id="auth-btn" style="padding: 5px 10px; background: #fff; color: #000; border: none; border-radius: 5px; cursor: pointer;" onclick="openAuthModal()">Iniciar Sesión / Registrarse</button>
            <button id="logout-btn" style="padding: 5px 10px; background: red; color: #fff; border: none; border-radius: 5px; cursor: pointer; display: none;" onclick="logout()">Cerrar Sesión</button>
        </div>
    </header>

    <div class="carousel">
        <div class="carousel-track">
            <div class="carousel-slide">
                <img src="vista/imagenes/111.jpg" alt="Promoción 1">
            </div>
            <div class="carousel-slide">
                <img src="vista/imagenes/prom1.jpg" alt="Promoción 2">
            </div>
            <div class="carousel-slide">
                <img src="vista/imagenes/prom2.jpg" alt="Promoción 3">
            </div>
        </div>
        <button class="carousel-btn prev" aria-label="Anterior">&#10094;</button>
        <button class="carousel-btn next" aria-label="Siguiente">&#10095;</button>
        <div class="carousel-indicators">
            <span class="dot active"></span>
            <span class="dot"></span>
            <span class="dot"></span>
        </div>
    </div>

    <nav>
        <a href="#gorras">Gorras</a>
        <a href="#vapers">Vapers</a>
        <a href="#ofertas">Ofertas</a>
    </nav>

    <div id="cart-wrapper">
        <div id="cart-icon" onclick="toggleCartDisplay()">🛒 <span id="cart-count">0</span></div>
        <div id="cart">
            <h3>🛒 Carrito</h3>
            <ul id="cart-items"></ul>
            <p><strong>Total:</strong> $<span id="total">0</span></p>
            <button onclick="iniciarCompra()">Pagar/Vaciar Carrito</button>
        </div>
    </div>

    <div class="container">
        <h2 id="gorras">Gorras</h2>
        <div class="products" id="gorras-list"></div>
        <h2 id="vapers">Vapers</h2>
        <div class="products" id="vapers-list"></div>
        <h2 id="ofertas">Ofertas</h2>
        <div class="offers">
            <div class="offer"><h3>Promo 1</h3><p>2x1 en Gorras seleccionadas</p></div>
            <div class="offer"><h3>Promo 2</h3><p>20% de descuento en Vapers frutales</p></div>
            <div class="offer"><h3>Promo 3</h3><p>Combo Gorra + Vaper $110.000</p></div>
        </div>
    </div>

    <footer>
        <p>© 2025 Citadino. Todos los derechos reservados.</p>
    </footer>

    <div id="modal">
        <div id="modal-content">
            <img id="modal-img" src="" alt="producto">
            <h3 id="modal-title"></h3>
            <p id="modal-desc"></p>
            <p><strong>Precio:</strong> $<span id="modal-price"></span></p>
            <button onclick="cerrarModal()">Cerrar</button>
        </div>
    </div>

    <div id="auth-modal">
        <div id="auth-content">
            <h3 id="auth-title">Iniciar Sesión</h3>
            <form id="auth-form" onsubmit="event.preventDefault(); handleAuth()">
                <input type="email" id="auth-email" placeholder="Correo Electrónico" required>
                <input type="password" id="auth-password" placeholder="Contraseña" required>
                <button type="submit">Continuar</button>
            </form>
            <p style="margin-top: 15px; font-size: 0.9rem;">
                <a href="#" onclick="toggleAuthMode(event)">¿No tienes cuenta? Regístrate aquí</a>
            </p>
            <button onclick="closeAuthModal()">&times;</button>
        </div>
    </div>

    <script>
        // --- Lógica de Autenticación (SIMULADA) ---
        let users = JSON.parse(localStorage.getItem('registeredUsers')) || [];
        let currentUser = JSON.parse(sessionStorage.getItem('currentUser')) || null;
        let isRegisterMode = false;

        const authModal = document.getElementById('auth-modal');
        const authTitle = document.getElementById('auth-title');
        const authBtn = document.getElementById('auth-btn');
        const logoutBtn = document.getElementById('logout-btn');
        const userGreeting = document.getElementById('user-greeting');
        const authLink = document.querySelector('#auth-modal a');

        function updateUIForAuth() {
            if (currentUser) {
                authBtn.style.display = 'none';
                logoutBtn.style.display = 'inline-block';
                userGreeting.style.display = 'inline-block';
                userGreeting.innerText = `Hola, ${currentUser.email.split('@')[0]}!`;
            } else {
                authBtn.style.display = 'inline-block';
                logoutBtn.style.display = 'none';
                userGreeting.style.display = 'none';
                userGreeting.innerText = '';
            }
        }

        function openAuthModal() {
            authModal.style.display = 'flex';
            isRegisterMode = true; 
            toggleAuthMode();
        }

        function closeAuthModal() {
            authModal.style.display = 'none';
            document.getElementById('auth-email').value = '';
            document.getElementById('auth-password').value = '';
        }

        function toggleAuthMode(event) {
            if (event) event.preventDefault();
            isRegisterMode = !isRegisterMode;
            if (isRegisterMode) {
                authTitle.innerText = 'Regístrate';
                authLink.innerText = '¿Ya tienes cuenta? Inicia Sesión';
            } else {
                authTitle.innerText = 'Iniciar Sesión';
                authLink.innerText = '¿No tienes cuenta? Regístrate aquí';
            }
        }

        function handleAuth() {
            const email = document.getElementById('auth-email').value;
            const password = document.getElementById('auth-password').value;

            if (isRegisterMode) {
                if (users.find(u => u.email === email)) {
                    alert('El correo ya está registrado. Intenta Iniciar Sesión.');
                    return;
                }
                users.push({ email, password });
                localStorage.setItem('registeredUsers', JSON.stringify(users)); 
                alert('Registro exitoso! Ahora puedes Iniciar Sesión.');
                toggleAuthMode();
            } else {
                const user = users.find(u => u.email === email && u.password === password);
                if (user) {
                    currentUser = user;
                    sessionStorage.setItem('currentUser', JSON.stringify(currentUser)); 
                    updateUIForAuth();
                    closeAuthModal();
                    alert('¡Bienvenido de nuevo!');
                    
                    // Si intenta comprar después de iniciar sesión, procede
                    if (document.getElementById('cart').dataset.checkoutPending === 'true') {
                        document.getElementById('cart').dataset.checkoutPending = 'false';
                        iniciarCompra(true); // Procede a la compra real
                    }

                } else {
                    alert('Credenciales inválidas o usuario no registrado.');
                }
            }
        }

        function logout() {
            currentUser = null;
            sessionStorage.removeItem('currentUser');
            alert('Sesión cerrada exitosamente.');
            updateUIForAuth();
        }

        // --- Inicio de la aplicación ---
        document.addEventListener('DOMContentLoaded', updateUIForAuth);

        // --- Datos de Productos ---
        const gorras = [
            {nombre:"Gorra Beige", precio:50000, descripcion:"Clásica gorra beige, ajustable y unisex.", img:"vista/imagenes/0.jpg"},
            {nombre:"Gorra Blanca", precio:48000, descripcion:"Diseño minimalista en color blanco, fresca y ligera.", img:"vista/imagenes/9.jpg"},
            {nombre:"Gorra Azul", precio:52000, descripcion:"Gorra deportiva azul, ideal para actividades al aire libre.", img:"vista/imagenes/8.jpg"},
            {nombre:"Gorra Roja", precio:49000, descripcion:"Gorra llamativa en color rojo, estilo urbano.", img:"vista/imagenes/7.jpg"},
            {nombre:"Gorra Gris", precio:55000, descripcion:"Elegante gorra gris combinable con cualquier outfit.", img:"vista/imagenes/6.jpg"},
            {nombre:"Gorra Verde", precio:53000, descripcion:"Gorra verde con visera curva, cómoda para el día a día.", img:"vista/imagenes/5.jpg"},
            {nombre:"Gorra Amarilla", precio:47000, descripcion:"Gorra vibrante amarilla, estilo casual.", img:"vista/imagenes/4.jpg"},
            {nombre:"Gorra Café", precio:51000, descripcion:"Diseño clásico en tono café, material resistente.", img:"vista/imagenes/3.jpg"},
            {nombre:"Gorra Rosa", precio:54000, descripcion:"Gorra juvenil en color rosa, ligera y moderna.", img:"vista/imagenes/2.jpg"},
            {nombre:"Gorra Morada", precio:56000, descripcion:"Exclusiva gorra morada, estilo fashion urbano.", img:"vista/imagenes/1.jpg"}
        ];
        const vapers = [
            {nombre:"Vaper Frutal", precio:80000, descripcion:"Sabor intenso a frutas tropicales, duración prolongada.", img:"vista/imagenes/25.jpg"},
            {nombre:"Vaper Menta", precio:82000, descripcion:"Fresco sabor a menta, sensación refrescante.", img:"vista/imagenes/29.jpg"},
            {nombre:"Vaper Tabaco", precio:85000, descripcion:"Auténtico sabor a tabaco clásico, elegante.", img:"vista/imagenes/20.jpg"},
            {nombre:"Vaper Cereza", precio:79000, descripcion:"Dulce sabor a cereza, ideal para quienes buscan frutales.", img:"vista/imagenes/21.jpg"},
            {nombre:"Vaper Mango", precio:81000, descripcion:"Exótico sabor a mango tropical, muy popular.", img:"vista/imagenes/26.jpg"},
            {nombre:"Vaper Uva", precio:83000, descripcion:"Delicioso sabor a uva morada, suave y aromático.", img:"vista/imagenes/22.jpg"},
            {nombre:"Vaper Piña", precio:84000, descripcion:"Refrescante sabor a piña, equilibrio entre dulce y ácido.", img:"vista/imagenes/24.jpg"},
            {nombre:"Vaper Sandía", precio:86000, descripcion:"Sabor dulce de sandía, refrescante para el verano.", img:"vista/imagenes/28.jpg"},
            {nombre:"Vaper Melón", precio:88000, descripcion:"Sabor fresco a melón verde, suave en cada calada.", img:"vista/imagenes/23.jpg"},
            {nombre:"Vaper Limón", precio:90000, descripcion:"Ácido y refrescante sabor a limón, explosión cítrica.", img:"vista/imagenes/27.jpg"}
        ];
        
        // --- Variables DOM y Carrito ---
        const gorrasList = document.getElementById("gorras-list");
        const vapersList = document.getElementById("vapers-list");
        const cartItems = document.getElementById("cart-items");
        const totalElement = document.getElementById("total");
        const cartElement = document.getElementById("cart");
        const cartCount = document.getElementById("cart-count");
        let cart = [];

        // --- NUEVA LÓGICA DE COMPRA ---
        function iniciarCompra(isLoginSuccessful = false) {
            if (cart.length === 0) {
                alert('El carrito está vacío. Agrega productos antes de comprar.');
                return;
            }

            if (!currentUser && !isLoginSuccessful) {
                alert('Debes iniciar sesión para completar la compra.');
                // Marca el carrito para saber que debe proceder al pago al loguearse
                cartElement.dataset.checkoutPending = 'true'; 
                openAuthModal();
            } else {
                // Simula la compra exitosa
                alert(`¡Compra exitosa! Total pagado: $${totalElement.innerText}. Gracias por tu compra, ${currentUser ? currentUser.email.split('@')[0] : 'Cliente'}!`);
                vaciarCarrito(false); // Vacía el carrito sin pedir login
            }
        }
        
        function vaciarCarrito(checkLogin = true){
            if (checkLogin && !currentUser) {
                iniciarCompra();
                return;
            }
            cart=[];
            renderCart();
            alert('Carrito vaciado.');
        }

        // --- Funciones de Productos y Carrito ---
        function renderProducts(products, container) {
            products.forEach((p)=>{
                const card = document.createElement("div");
                card.className="card";
                card.innerHTML=`
                    <img src="${p.img}" alt="${p.nombre}"> 
                    <h3>${p.nombre}</h3> 
                    <p><strong>$${p.precio.toLocaleString()}</strong></p> 
                    <button onclick="addToCart('${p.nombre}',${p.precio})">Añadir</button> 
                    <button onclick='verMas("${p.nombre}","${p.descripcion}",${p.precio},"${p.img}")'>Ver más</button>
                `;
                container.appendChild(card);
            });
        }

        // Ya no verifica el login para añadir al carrito
        function addToCart(nombre, precio) {
            const item = cart.find(i=>i.nombre===nombre);
            if(item) {
                item.cantidad++;
            } else {
                cart.push({nombre, precio, cantidad:1});
            }
            renderCart();
        }

        function changeQty(nombre, delta) {
            const item = cart.find(i=>i.nombre===nombre);
            if(item){
                item.cantidad += delta;
                if(item.cantidad<=0) cart = cart.filter(i=>i.nombre!==nombre);
            }
            renderCart();
        }

        function renderCart() {
            cartItems.innerHTML="";
            let total=0;
            let count = 0;
            cart.forEach(i=>{
                total+=i.precio*i.cantidad;
                count+=i.cantidad;
                const li=document.createElement("li");
                li.innerHTML=`
                    <span>${i.nombre} x${i.cantidad}</span> 
                    <button class='qty-btn' onclick="changeQty('${i.nombre}',-1)">-</button> 
                    <button class='qty-btn' onclick="changeQty('${i.nombre}',1)">+</button> 
                    <button onclick="changeQty('${i.nombre}',-999)">X</button>
                `;
                cartItems.appendChild(li);
            });
            totalElement.innerText=total.toLocaleString();
            cartCount.innerText=count;
        }

        function toggleCartDisplay() {
            cartElement.classList.toggle('open');
        }

        function verMas(nombre, desc, precio, img){
            document.getElementById("modal-img").src = img;
            document.getElementById("modal-title").innerText = nombre;
            document.getElementById("modal-desc").innerText = desc;
            document.getElementById("modal-price").innerText = precio.toLocaleString();
            document.getElementById("modal").style.display = "flex";
        }

        function cerrarModal(){
            document.getElementById("modal").style.display = "none";
        }

        renderProducts(gorras,gorrasList);
        renderProducts(vapers,vapersList);

        // --- Lógica de Arrastre (Drag and Drop) del Carrito ---
        const cartWrapper = document.getElementById('cart-wrapper');
        let isDragging = false;
        let offset = { x: 0, y: 0 };

        cartWrapper.addEventListener('mousedown', dragStart);
        document.addEventListener('mouseup', dragEnd);
        document.addEventListener('mousemove', drag);
        
        // Para dispositivos táctiles
        cartWrapper.addEventListener('touchstart', (e) => {
            if (e.target.closest('#cart') === null) {
                dragStart(e.touches[0]);
            }
        });
        document.addEventListener('touchend', dragEnd);
        document.addEventListener('touchmove', (e) => {
            if (e.touches.length > 0) {
                drag(e.touches[0]);
            }
        });

        function dragStart(e) {
            if (e.target.closest('#cart') === null) {
                isDragging = true;
                const clientX = e.clientX || e.pageX;
                const clientY = e.clientY || e.pageY;

                offset = {
                    x: clientX - cartWrapper.offsetLeft,
                    y: clientY - cartWrapper.offsetTop
                };
                cartWrapper.style.cursor = 'grabbing';
            }
        }

        function drag(e) {
            if (!isDragging) return;
            
            const clientX = e.clientX || e.pageX;
            const clientY = e.clientY || e.pageY;

            let newX = clientX - offset.x;
            let newY = clientY - offset.y;
            
            const maxWidth = window.innerWidth - cartWrapper.offsetWidth;
            const maxHeight = window.innerHeight - cartWrapper.offsetHeight;

            newX = Math.max(0, Math.min(newX, maxWidth));
            newY = Math.max(0, Math.min(newY, maxHeight));

            cartWrapper.style.left = newX + 'px';
            cartWrapper.style.top = newY + 'px';
        }

        function dragEnd() {
            isDragging = false;
            cartWrapper.style.cursor = 'move';
        }

        // --- Carrusel JS ---
        const track = document.querySelector(".carousel-track");
        const slides = Array.from(track.children);
        const nextBtn = document.querySelector(".carousel-btn.next");
        const prevBtn = document.querySelector(".carousel-btn.prev");
        const dots = document.querySelectorAll(".dot");
        let currentIndex = 0;
        let autoSlide = setInterval(moveToNext, 5000);

        function updateCarousel() {
            track.style.transform = `translateX(-${currentIndex * 100}%)`;
            dots.forEach(dot => dot.classList.remove("active"));
            dots[currentIndex].classList.add("active");
        }

        function moveToNext() {
            currentIndex = (currentIndex + 1) % slides.length;
            updateCarousel();
        }

        function moveToPrev() {
            currentIndex = (currentIndex - 1 + slides.length) % slides.length;
            updateCarousel();
        }

        nextBtn.addEventListener("click", () => {
            moveToNext();
            resetAutoSlide();
        });

        prevBtn.addEventListener("click", () => {
            moveToPrev();
            resetAutoSlide();
        });

        dots.forEach((dot, index) => {
            dot.addEventListener("click", () => {
                currentIndex = index;
                updateCarousel();
                resetAutoSlide();
            });
        });

        function resetAutoSlide() {
            clearInterval(autoSlide);
            autoSlide = setInterval(moveToNext, 5000);
        }
    </script>
</body>
</html>
