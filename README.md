# Sheffield-manufacturing
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sheffield Manufacturing | Premium Stainless Steel Holloware & Sanware</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-bg: #0a0a0a;
            --secondary-bg: #111111;
            --card-bg: #1a1a1a;
            --accent: #c9a96e;
            --text-primary: #ffffff;
            --text-secondary: #a0a0a0;
            --text-muted: #666666;
            --border: #2a2a2a;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--primary-bg);
            color: var(--text-primary);
            line-height: 1.6;
            overflow-x: hidden;
        }

        h1, h2, h3, h4 {
            font-family: 'Playfair Display', serif;
            font-weight: 600;
            line-height: 1.2;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(10, 10, 10, 0.95);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid var(--border);
            z-index: 1000;
            padding: 20px 0;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 24px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--text-primary);
            text-decoration: none;
            letter-spacing: 1px;
        }

        .logo span {
            color: var(--accent);
        }

        .nav-links {
            display: flex;
            gap: 40px;
            list-style: none;
        }

        .nav-links a {
            color: var(--text-secondary);
            text-decoration: none;
            font-size: 0.9rem;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: var(--accent);
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            color: var(--text-primary);
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 120px 24px 80px;
            background: linear-gradient(135deg, var(--primary-bg) 0%, #1a1a1a 100%);
            position: relative;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: radial-gradient(circle at 30% 50%, rgba(201, 169, 110, 0.08) 0%, transparent 50%);
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
        }

        .section-label {
            display: block;
            font-size: 0.85rem;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: 3px;
            color: var(--accent);
            margin-bottom: 24px;
        }

        .hero h1 {
            font-size: clamp(2.5rem, 6vw, 4.5rem);
            margin-bottom: 24px;
            letter-spacing: -1px;
        }

        .hero p {
            font-size: 1.25rem;
            color: var(--text-secondary);
            margin-bottom: 40px;
            line-height: 1.8;
        }

        .cta-button {
            display: inline-block;
            padding: 16px 40px;
            background: var(--accent);
            color: var(--primary-bg);
            text-decoration: none;
            font-weight: 600;
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            border-radius: 2px;
            transition: all 0.3s;
            border: 2px solid var(--accent);
        }

        .cta-button:hover {
            background: transparent;
            color: var(--accent);
        }

        /* Section Styles */
        section {
            padding: 100px 0;
        }

        .section-header {
            text-align: center;
            margin-bottom: 64px;
        }

        .section-header h2 {
            font-size: clamp(2rem, 4vw, 3rem);
            margin-bottom: 16px;
        }

        .section-header p {
            color: var(--text-secondary);
            max-width: 600px;
            margin: 0 auto;
            font-size: 1.1rem;
        }

        /* About Section */
        .about {
            background: var(--secondary-bg);
        }

        .about-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 64px;
            align-items: center;
        }

        .about-text h3 {
            font-size: 2rem;
            margin-bottom: 24px;
        }

        .about-text p {
            color: var(--text-secondary);
            margin-bottom: 16px;
            font-size: 1.05rem;
            line-height: 1.8;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 32px;
            margin-top: 40px;
        }

        .stat-item {
            text-align: center;
            padding: 24px;
            background: var(--card-bg);
            border: 1px solid var(--border);
        }

        .stat-number {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            font-weight: 700;
            color: var(--accent);
            display: block;
        }

        .stat-label {
            font-size: 0.85rem;
            color: var(--text-secondary);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-top: 8px;
        }

        /* Products Section */
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 32px;
        }

        .product-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            padding: 40px 32px;
            text-align: center;
            transition: all 0.3s;
        }

        .product-card:hover {
            border-color: var(--accent);
            transform: translateY(-4px);
        }

        .product-icon {
            width: 64px;
            height: 64px;
            margin: 0 auto 24px;
            background: rgba(201, 169, 110, 0.1);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            color: var(--accent);
        }

        .product-card h3 {
            font-size: 1.25rem;
            margin-bottom: 12px;
        }

        .product-card p {
            color: var(--text-secondary);
            font-size: 0.95rem;
            line-height: 1.7;
        }

        /* Manufacturing Section */
        .manufacturing {
            background: var(--secondary-bg);
        }

        .manufacturing-content {
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .manufacturing-content p {
            color: var(--text-secondary);
            font-size: 1.1rem;
            line-height: 1.8;
            margin-bottom: 20px;
        }

        .brand-partners {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 48px;
            margin-top: 48px;
            flex-wrap: wrap;
        }

        .brand-item {
            text-align: center;
            padding: 24px;
        }

        .brand-item h4 {
            color: var(--accent);
            font-size: 1.1rem;
            margin-bottom: 4px;
        }

        .brand-item p {
            color: var(--text-muted);
            font-size: 0.85rem;
        }

        /* Gallery Section */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 24px;
        }

        .gallery-item {
            aspect-ratio: 4/3;
            background: var(--card-bg);
            border: 1px solid var(--border);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-muted);
            font-size: 0.9rem;
            position: relative;
            overflow: hidden;
            cursor: pointer;
        }

        .gallery-item::before {
            content: '🔍 Click to enlarge';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(0,0,0,0.8);
            color: var(--text-secondary);
            padding: 12px;
            font-size: 0.85rem;
            transform: translateY(100%);
            transition: transform 0.3s;
        }

        .gallery-item:hover::before {
            transform: translateY(0);
        }

        /* Order Section */
        .order {
            background: var(--secondary-bg);
        }

        .order-content {
            max-width: 700px;
            margin: 0 auto;
        }

        .order-info {
            background: var(--card-bg);
            border: 1px solid var(--border);
            padding: 40px;
            margin-bottom: 40px;
        }

        .order-info p {
            color: var(--text-secondary);
            font-size: 1.05rem;
            line-height: 1.8;
        }

        .form-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        .form-group {
            margin-bottom: 20px;
        }

        .form-group.full-width {
            grid-column: 1 / -1;
        }

        label {
            display: block;
            font-size: 0.85rem;
            font-weight: 500;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: var(--text-secondary);
            margin-bottom: 8px;
        }

        input, textarea {
            width: 100%;
            padding: 14px 16px;
            background: var(--card-bg);
            border: 1px solid var(--border);
            color: var(--text-primary);
            font-family: 'Inter', sans-serif;
            font-size: 1rem;
            transition: border-color 0.3s;
        }

        input:focus, textarea:focus {
            outline: none;
            border-color: var(--accent);
        }

        textarea {
            min-height: 120px;
            resize: vertical;
        }

        .submit-btn {
            width: 100%;
            padding: 16px;
            background: var(--accent);
            color: var(--primary-bg);
            border: 2px solid var(--accent);
            font-family: 'Inter', sans-serif;
            font-size: 0.9rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 2px;
            cursor: pointer;
            transition: all 0.3s;
        }

        .submit-btn:hover {
            background: transparent;
            color: var(--accent);
        }

        /* Contact Section */
        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
        }

        .contact-card {
            background: var(--card-bg);
            border: 1px solid var(--border);
            padding: 40px 32px;
        }

        .contact-card h3 {
            font-size: 1rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: var(--accent);
            margin-bottom: 24px;
        }

        .contact-card p {
            color: var(--text-secondary);
            margin-bottom: 12px;
            font-size: 1rem;
            line-height: 1.8;
        }

        .contact-card a {
            color: var(--text-secondary);
            text-decoration: none;
            transition: color 0.3s;
        }

        .contact-card a:hover {
            color: var(--accent);
        }

        /* Footer */
        footer {
            background: var(--primary-bg);
            border-top: 1px solid var(--border);
            padding: 40px 0;
            text-align: center;
        }

        footer p {
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        footer .footer-links {
            display: flex;
            justify-content: center;
            gap: 32px;
            margin-bottom: 24px;
            list-style: none;
        }

        footer .footer-links a {
            color: var(--text-secondary);
            text-decoration: none;
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            transition: color 0.3s;
        }

        footer .footer-links a:hover {
            color: var(--accent);
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .mobile-menu-btn {
                display: block;
            }

            .about-grid {
                grid-template-columns: 1fr;
                gap: 40px;
            }

            .stats-grid {
                grid-template-columns: 1fr 1fr;
                gap: 16px;
            }

            .form-grid {
                grid-template-columns: 1fr;
            }

            .brand-partners {
                gap: 24px;
            }

            section {
                padding: 60px 0;
            }
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .animate {
            animation: fadeInUp 0.8s ease forwards;
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav>
        <div class="nav-container">
            <a href="#" class="logo">Sheffield<span>.</span></a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#products">Products</a></li>
                <li><a href="#manufacturing">Manufacturing</a></li>
                <li><a href="#order">Orders</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <button class="mobile-menu-btn">☰</button>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <span class="section-label">Est. South Africa</span>
            <h1>Manufacturers of Premium Stainless Steel Holloware & Sanware</h1>
            <p>Sheffield Manufacturing is a South African based enterprise that provides Citware holloware & sanware and Powerflow Exhaust Systems to global markets.</p>
            <a href="#order" class="cta-button">Place an Order</a>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="container">
            <div class="section-header">
                <span class="section-label">Our Company</span>
                <h2>About Sheffield Manufacturing</h2>
            </div>
            <div class="about-grid">
                <div class="about-text">
                    <h3>A Legacy of Quality Craftsmanship</h3>
                    <p>Sheffield Manufacturing has established itself as a leading South African manufacturer of premium stainless steel products. Our commitment to excellence drives every aspect of our production process.</p>
                    <p>We combine traditional craftsmanship with modern manufacturing techniques to deliver products that meet the highest international standards. Our facility in Jacobs, Durban, serves both local and global markets.</p>
                    <div class="stats-grid">
                        <div class="stat-item">
                            <span class="stat-number">25+</span>
                            <span class="stat-label">Years Experience</span>
                        </div>
                        <div class="stat-item">
                            <span class="stat-number">Global</span>
                            <span class="stat-label">Market Reach</span>
                        </div>
                    </div>
                </div>
                <div class="about-text">
                    <h3>Our Commitment to Excellence</h3>
                    <p>Strict quality control is applied to all products produced. These products are then stored in our large on-site warehouse, enabling us to satisfy our customers' needs efficiently and reliably.</p>
                    <p>We take pride in our ability to deliver consistent, high-quality stainless steel products that serve both domestic and international markets with distinction.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">
        <div class="container">
            <div class="section-header">
                <span class="section-label">What We Offer</span>
                <h2>Our Product Range</h2>
            </div>
            <div class="products-grid">
                <div class="product-card">
                    <div class="product-icon">🏠</div>
                    <h3>Citware Holloware</h3>
                    <p>Premium stainless steel holloware products for domestic and commercial kitchens. Durable, hygienic, and built to last.</p>
                </div>
                <div class="product-card">
                    <div class="product-icon">🚿</div>
                    <h3>Citware Sanware</h3>
                    <p>High-quality sanitary ware products including basins, sinks, and bathroom fixtures with superior finish.</p>
                </div>
                <div class="product-card">
                    <div class="product-icon">🔧</div>
                    <h3>Powerflow Exhausts</h3>
                    <p>Performance exhaust systems engineered for optimal flow and durability. Available for various vehicle applications.</p>
                </div>
                <div class="product-card">
                    <div class="product-icon">🏭</div>
                    <h3>Custom Fabrication</h3>
                    <p>Bespoke stainless steel fabrication services tailored to specific industrial and commercial requirements.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Manufacturing Section -->
    <section class="manufacturing" id="manufacturing">
        <div class="container">
            <div class="section-header">
                <span class="section-label">Our Process</span>
                <h2>Manufacturing Excellence</h2>
            </div>
            <div class="manufacturing-content">
                <p>Our state-of-the-art manufacturing facility in Jacobs, Durban, is equipped with modern machinery and staffed by skilled craftsmen. Every product undergoes rigorous quality control to ensure it meets our exacting standards.</p>
                <p>From raw stainless steel to finished products, we manage every step of the production process in-house. This vertical integration allows us to maintain consistent quality while keeping costs competitive.</p>
                <p>Our large on-site warehouse ensures we can fulfill orders promptly, maintaining a reliable supply chain for our valued customers worldwide.</p>
            </div>
            <div class="brand-partners">
                <div class="brand-item">
                    <h4>Powerflow Exhausts</h4>
                    <p>Performance Systems</p>
                </div>
                <div class="brand-item">
                    <h4>Columbus Stainless</h4>
                    <p>Steel Supplier</p>
                </div>
                <div class="brand-item">
                    <h4>Make Sure It's Stainless</h4>
                    <p>Quality Guarantee</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section class="gallery" id="gallery">
        <div class="container">
            <div class="section-header">
                <span class="section-label">Our Facility</span>
                <h2>Manufacturing Gallery</h2>
                <p>Click on any image to enlarge and view our production process in detail.</p>
            </div>
            <div class="gallery-grid">
                <div class="gallery-item">Factory Floor - Press Operations</div>
                <div class="gallery-item">Quality Control Station</div>
                <div class="gallery-item">Assembly Line</div>
                <div class="gallery-item">Warehouse Storage</div>
                <div class="gallery-item">Packaging Department</div>
                <div class="gallery-item">Finished Products</div>
            </div>
        </div>
    </section>

    <!-- Order Section -->
    <section class="order" id="order">
        <div class="container">
            <div class="section-header">
                <span class="section-label">Get Started</span>
                <h2>Place an Order</h2>
            </div>
            <div class="order-content">
                <div class="order-info">
                    <p>We will contact you within 24 hours to confirm and make the necessary arrangements to facilitate your order. Please assist us by providing all your contact details, as well as the quantity and item numbers of the articles that you would like to purchase.</p>
                </div>
                <form id="orderForm">
                    <div class="form-grid">
                        <div class="form-group">
                            <label for="name">Name</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="company">Company</label>
                            <input type="text" id="company" name="company">
                        </div>
                        <div class="form-group">
                            <label for="phone">Phone</label>
                            <input type="tel" id="phone" name="phone" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="mobile">Mobile</label>
                            <input type="tel" id="mobile" name="mobile">
                        </div>
                        <div class="form-group full-width">
                            <label for="articles">Articles of Interest</label>
                            <textarea id="articles" name="articles" placeholder="Please specify item numbers and quantities..."></textarea>
                        </div>
                        <div class="form-group full-width">
                            <button type="submit" class="submit-btn">Submit Order Request</button>
                        </div>
                    </div>
                </form>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="container">
            <div class="section-header">
                <span class="section-label">Reach Out</span>
                <h2>Contact Us</h2>
            </div>
            <div class="contact-grid">
                <div class="contact-card">
                    <h3>Physical Address</h3>
                    <p>245 Quality Street</p>
                    <p>Jacobs</p>
                    <p>4052</p>
                    <p>South Africa</p>
                </div>
                <div class="contact-card">
                    <h3>Postal Address</h3>
                    <p>P.O. Box 12132</p>
                    <p>Jacobs</p>
                    <p>4026</p>
                    <p>South Africa</p>
                </div>
                <div class="contact-card">
                    <h3>Contact Details</h3>
                    <p><strong>Tel:</strong> 27 31 461 2171</p>
                    <p><strong>Fax:</strong> 27 31 461 2175</p>
                    <p><strong>Email:</strong> <a href="mailto:orders@sheffieldmanufacturing.co.za">orders@sheffieldmanufacturing.co.za</a></p>
                </div>
                <div class="contact-card">
                    <h3>Business Hours</h3>
                    <p>Monday - Friday</p>
                    <p>8:00 AM - 5:00 PM</p>
                    <p>Saturday - Sunday</p>
                    <p>Closed</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <ul class="footer-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#contact">Contact</a></li>
                <li><a href="#about">Profile</a></li>
                <li><a href="#products">Products</a></li>
                <li><a href="#order">Orders</a></li>
            </ul>
            <p> Sheffield Manufacturing. All rights reserved. Manufacturers of Holloware & Sanware.</p>
        </div>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Form submission handler
        document.getElementById('orderForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Thank you for your order request. We will contact you within 24 hours to confirm the details.');
            this.reset();
        });

        // Mobile menu toggle
        document.querySelector('.mobile-menu-btn').addEventListener('click', function() {
            const navLinks = document.querySelector('.nav-links');
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
        });

        // Add scroll effect to navigation
        window.addEventListener('scroll', function() {
            const nav = document.querySelector('nav');
            if (window.scrollY > 50) {
                nav.style.background = 'rgba(10, 10, 10, 0.98)';
            } else {
                nav.style.background = 'rgba(10, 10, 10, 0.95)';
            }
        });
    </script>
</body>
</html>
