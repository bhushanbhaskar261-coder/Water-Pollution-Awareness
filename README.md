<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Water Pollution Awareness</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      line-height: 1.6;
      background: #f4f9ff;
      color: #222;
    }

    header {
      background: linear-gradient(to right, #0077b6, #00b4d8);
      color: white;
      padding: 20px 40px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      position: sticky;
      top: 0;
      z-index: 1000;
    }

    header h1 {
      font-size: 28px;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 20px;
      font-weight: bold;
      transition: 0.3s;
    }

    nav a:hover {
      color: #caf0f8;
    }

    .hero {
      height: 90vh;
      background: url('https://images.unsplash.com/photo-1507525428034-b723cf961d3e') center/cover no-repeat;
      display: flex;
      justify-content: center;
      align-items: center;
      text-align: center;
      color: white;
      padding: 20px;
    }

    .hero-content {
      background: rgba(0,0,0,0.6);
      padding: 40px;
      border-radius: 15px;
      max-width: 700px;
    }

    .hero h2 {
      font-size: 50px;
      margin-bottom: 20px;
    }

    .hero p {
      font-size: 20px;
      margin-bottom: 20px;
    }

    .btn {
      display: inline-block;
      padding: 12px 25px;
      background: #00b4d8;
      color: white;
      text-decoration: none;
      border-radius: 5px;
      transition: 0.3s;
    }

    .btn:hover {
      background: #0077b6;
    }

    section {
      padding: 60px 40px;
    }

    .section-title {
      text-align: center;
      margin-bottom: 40px;
      color: #0077b6;
      font-size: 36px;
    }

    .cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 25px;
    }

    .card {
      background: white;
      padding: 25px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }

    .card:hover {
      transform: translateY(-8px);
    }

    .card h3 {
      margin-bottom: 15px;
      color: #0096c7;
    }

    .about {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 40px;
      align-items: center;
    }

    .about img {
      width: 100%;
      border-radius: 15px;
    }

    .stats {
      background: #0077b6;
      color: white;
      text-align: center;
    }

    .stats-container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
    }

    .stat-box h2 {
      font-size: 40px;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .gallery img {
      width: 100%;
      height: 250px;
      object-fit: cover;
      border-radius: 12px;
      transition: transform 0.3s;
    }

    .gallery img:hover {
      transform: scale(1.05);
    }

    .contact-form {
      max-width: 600px;
      margin: auto;
      background: white;
      padding: 30px;
      border-radius: 12px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }

    .contact-form input,
    .contact-form textarea {
      width: 100%;
      padding: 12px;
      margin-bottom: 15px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }

    .contact-form button {
      width: 100%;
      padding: 12px;
      border: none;
      background: #0077b6;
      color: white;
      border-radius: 5px;
      cursor: pointer;
      font-size: 16px;
    }

    .contact-form button:hover {
      background: #023e8a;
    }

    footer {
      background: #023e8a;
      color: white;
      text-align: center;
      padding: 20px;
    }

    @media(max-width: 768px) {
      .hero h2 {
        font-size: 36px;
      }

      header {
        flex-direction: column;
      }

      nav {
        margin-top: 10px;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>Water Pollution Awareness</h1>
    <nav>
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#causes">Causes</a>
      <a href="#effects">Effects</a>
      <a href="#gallery">Gallery</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero" id="home">
    <div class="hero-content">
      <h2>Save Water, Save Life</h2>
      <p>Water pollution is one of the biggest environmental problems affecting humans, animals, and marine life.</p>
      <a href="#about" class="btn">Learn More</a>
    </div>
  </section>

  <section id="about">
    <h2 class="section-title">About Water Pollution</h2>
    <div class="about">
      <img src="https://images.unsplash.com/photo-1497436072909-60f360e1d4b1" alt="Water Pollution">
      <div>
        <p>
          Water pollution occurs when harmful substances such as chemicals, plastics, sewage, and industrial waste contaminate rivers, lakes, oceans, and groundwater.
          It affects drinking water, aquatic life, agriculture, and human health.
        </p>
        <br>
        <p>
          Protecting water resources is necessary for a healthy environment and sustainable future.
        </p>
      </div>
    </div>
  </section>

  <section id="causes">
    <h2 class="section-title">Main Causes</h2>
    <div class="cards">
      <div class="card">
        <h3>Industrial Waste</h3>
        <p>Factories release toxic chemicals and waste into rivers and lakes.</p>
      </div>

      <div class="card">
        <h3>Plastic Pollution</h3>
        <p>Plastic bottles, bags, and waste pollute oceans and harm marine animals.</p>
      </div>

      <div class="card">
        <h3>Sewage Water</h3>
        <p>Untreated sewage contaminates clean water sources and spreads diseases.</p>
      </div>

      <div class="card">
        <h3>Agricultural Chemicals</h3>
        <p>Fertilizers and pesticides mix with rainwater and enter water bodies.</p>
      </div>
    </div>
  </section>

  <section id="effects">
    <h2 class="section-title">Effects of Water Pollution</h2>
    <div class="cards">
      <div class="card">
        <h3>Health Problems</h3>
        <p>Polluted water causes diseases like cholera, typhoid, and diarrhea.</p>
      </div>

      <div class="card">
        <h3>Death of Marine Life</h3>
        <p>Fish and aquatic organisms die because of toxic chemicals and plastic waste.</p>
      </div>

      <div class="card">
        <h3>Environmental Damage</h3>
        <p>Pollution destroys aquatic ecosystems and reduces biodiversity.</p>
      </div>

      <div class="card">
        <h3>Water Scarcity</h3>
        <p>Clean drinking water becomes limited due to contamination.</p>
      </div>
    </div>
  </section>

  <section class="stats">
    <h2 class="section-title" style="color:white;">Global Water Facts</h2>
    <div class="stats-container">
      <div class="stat-box">
        <h2>2B+</h2>
        <p>People lack safe drinking water</p>
      </div>

      <div class="stat-box">
        <h2>8M+</h2>
        <p>Tons of plastic enter oceans yearly</p>
      </div>

      <div class="stat-box">
        <h2>70%</h2>
        <p>Earth surface covered by water</p>
      </div>
    </div>
  </section>

  <section id="gallery">
    <h2 class="section-title">Gallery</h2>
    <div class="gallery">
      <img src="https://images.unsplash.com/photo-1506744038136-46273834b3fb" alt="River Pollution">
      <img src="https://images.unsplash.com/photo-1518837695005-2083093ee35b" alt="Ocean Pollution">
      <img src="https://images.unsplash.com/photo-1527489377706-5bf97e608852" alt="Plastic Waste">
      <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee" alt="Clean Water">
    </div>
  </section>

  <section id="contact">
    <h2 class="section-title">Contact Us</h2>
    <div class="contact-form">
      <form>
        <input type="text" placeholder="Your Name" required>
        <input type="email" placeholder="Your Email" required>
        <textarea rows="5" placeholder="Your Message"></textarea>
        <button type="submit">Send Message</button>
      </form>
    </div>
  </section>

  <footer>
    <p>© 2026 Water Pollution Awareness Website | Created for Educational Purpose</p>
  </footer>

</body>
</html>

