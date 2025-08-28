**<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Business Website</title>
  <style>
    /* General reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background-color: #f9f9f9;
      color: #333;
    }

    header {
      background-color: #1e3a8a; /* Blue */
      color: white;
      padding: 15px 50px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    header h1 {
      font-size: 24px;
      font-weight: bold;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 20px;
    }

    nav ul li a {
      color: white;
      text-decoration: none;
      font-size: 16px;
    }

    nav ul li a:hover {
      text-decoration: underline;
    }

    .hero {
      text-align: center;
      padding: 100px 20px;
      background-color: #3b82f6; /* Light blue */
      color: white;
    }

    .hero h2 {
      font-size: 40px;
      margin-bottom: 20px;
    }

    .hero p {
      font-size: 18px;
      margin-bottom: 30px;
    }

    .hero a {
      background: white;
      color: #1e3a8a;
      padding: 12px 25px;
      text-decoration: none;
      font-weight: bold;
      border-radius: 5px;
    }

    .hero a:hover {
      background: #e5e7eb;
    }

    .section {
      padding: 60px 50px;
      text-align: center;
    }

    .section h3 {
      font-size: 28px;
      margin-bottom: 20px;
      color: #1e3a8a;
    }

    .footer {
      background: #1e3a8a;
      color: white;
      text-align: center;
      padding: 20px;
      margin-top: 40px;
    }
  </style>
</head>
<body>
  <!-- Header -->
  <header>
    <h1>My Business</h1>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">Services</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <h2>Welcome to Our Business</h2>
    <p>We provide professional solutions to help your business grow.</p>
    <a href="#contact">Get Started</a>
  </section>

  <!-- Services Section -->
  <section class="section">
    <h3>Our Services</h3>
    <p>We offer web design, digital marketing, and IT consulting tailored to your needs.</p>
  </section>

  <!-- About Section -->
  <section class="section">
    <h3>About Us</h3>
    <p>We are a team of professionals dedicated to delivering high-quality services with a customer-first approach.</p>
  </section>

  <!-- Footer -->
  <footer class="footer" id="contact">
    <p>Contact us: info@mybusiness.com | +123 456 7890</p>
    <p>&copy; 2025 My Business. All rights reserved.</p>
  </footer>
</body>
</html>
**
