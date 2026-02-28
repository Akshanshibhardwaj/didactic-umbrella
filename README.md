<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Raj Concretes - Premium Concrete Solutions</title>
    <style>
        /* CSS Styles */
        :root {
            --primary-color: #ff9800; /* Orange */
            --dark-color: #333;
            --light-color: #f4f4f4;
            --white: #fff;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            line-height: 1.6;
            background-color: var(--light-color);
            color: var(--dark-color);
        }

        a {
            text-decoration: none;
            color: var(--dark-color);
        }

        ul {
            list-style: none;
        }

        /* Navbar */
        .navbar {
            background: var(--dark-color);
            color: var(--white);
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 2rem;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
        }

        .navbar .logo {
            font-size: 1.5rem;
            font-weight: bold;
            color: var(--primary-color);
        }

        .nav-links {
            display: flex;
        }

        .nav-links li {
            padding: 0 1rem;
        }

        .nav-links a:hover {
            color: var(--primary-color);
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://source.unsplash.com/1600x900/?construction,concrete');
            background-size: cover;
            background-position: center;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: var(--white);
            padding: 0 1rem;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
        }

        .btn {
            display: inline-block;
            background: var(--primary-color);
            color: var(--white);
            padding: 0.8rem 2rem;
            border: none;
            cursor: pointer;
            font-size: 1.1rem;
            border-radius: 5px;
            transition: 0.3s;
        }

        .btn:hover {
            background: #e68900;
        }

        /* Services Section */
        .services {
            padding: 4rem 2rem;
            text-align: center;
        }

        .section-title {
            margin-bottom: 3rem;
            font-size: 2rem;
        }

        .service-container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 2rem;
        }

        .service-card {
            background: var(--white);
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            width: 300px;
        }

        .service-card h3 {
            margin-bottom: 1rem;
            color: var(--primary-color);
        }

        /* Contact Section */
        .contact {
            padding: 4rem 2rem;
            background: var(--white);
        }

        .contact-container {
            max-width: 600px;
            margin: 0 auto;
        }

        form {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        input, textarea {
            padding: 1rem;
            border: 1px solid #ddd;
            border-radius: 5px;
            width: 100%;
        }

        /* Footer */
        footer {
            background: var(--dark-color);
            color: var(--white);
            text-align: center;
            padding: 2rem;
            margin-top: auto;
        }

        /* Mobile Responsiveness */
        @media (max-width: 768px) {
            .nav-links {
                display: none; /* Simple hide for mobile for this demo */
            }
            .hero h1 {
                font-size: 2rem;
            }
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav class="navbar">
        <div class="logo">Raj Concretes</div>
        <ul class="nav-links">
            <li><a href="#home">Home</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <h1>Strong Foundations, Bright Future</h1>
        <p>Supplier of High-Quality Ready Mix Concrete & Construction Materials</p>
        <a href="#contact" class="btn">Get a Quote</a>
    </section>

    <!-- Services Section -->
    <section id="services" class="services">
        <h2 class="section-title">Our Services</h2>
        <div class="service-container">
            <div class="service-card">
                <h3>Ready Mix Concrete (RMC)</h3>
                <p>High-grade ready mix concrete for all types of construction projects with timely delivery.</p>
            </div>
            <div class="service-card">
                <h3>Concrete Pump Services</h3>
                <p>Advanced boom pumps and line pumps for efficient concrete placement at height.</p>
            </div>
            <div class="service-card">
                <h3>Construction Aggregates</h3>
                <p>Supply of premium sand, gravel, and stone aggregates for foundation work.</p>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="services" style="background-color: #e9e9e9;">
        <h2 class="section-title">About Raj Concretes</h2>
        <p style="max-width: 800px; margin: 0 auto;">
            We are a leading provider of construction materials and ready-mix concrete. 
            With years of experience in the industry, we are committed to delivering quality 
            and strength to your structures. Our state-of-the-art batching plants ensure 
            consistency and durability in every cubic meter.
        </p>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <h2 class="section-title">Contact Us</h2>
        <div class="contact-container">
            <form id="contactForm">
                <input type="text" placeholder="Your Name" required>
                <input type="email" placeholder="Your Email" required>
                <input type="tel" placeholder="Phone Number" required>
                <textarea rows="5" placeholder="Requirement Details (e.g., Grade of Concrete, Quantity)" required></textarea>
                <button type="submit" class="btn">Send Inquiry</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2024 Raj Concretes. All Rights Reserved.</p>
    </footer>

    <script>
        // Simple JavaScript for Form Handling
        document.getElementById('contactForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Thank you for contacting Raj Concretes! We will get back to you shortly.');
            this.reset();
        });
    </script>

</body>
</html>
