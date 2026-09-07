<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Purifying Tiler Nigeria Limited</title>
  <meta name="description" content="Expert tile installation, restoration, and antimicrobial surface treatments for homes, hotels, and clinics across Nigeria." />
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;700&family=Inter:wght@400;600&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header class="site-header">
    <div class="container header-inner">
      <!-- Logo (image file) -->
      <a class="logo" href="#">
        <img src="assets/logo-clean-tile.svg" alt="Purifying Tiler logo" class="site-logo">
      </a>

      <nav class="nav">
        <button class="nav-toggle" aria-expanded="false" aria-controls="nav-list">Menu</button>
        <ul id="nav-list" class="nav-list">
          <li><a href="#services">Services</a></li>
          <li><a href="#projects">Projects</a></li>
          <li><a href="#about">About</a></li>
          <li><a href="#contact" class="cta">Get a Quote</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container hero-inner">
        <div class="hero-copy">
          <h1>Beautiful tiles. Healthier spaces.</h1>
          <p class="lead">Expert tile installation, restorative cleaning, and antimicrobial surface treatments for homes, hotels, and clinics across Nigeria.</p>
          <div class="hero-ctas">
            <a href="#contact" class="btn btn-primary">Request a Free Quote</a>
            <a href="#projects" class="btn btn-outline">See Our Projects</a>
          </div>
        </div>
        <div class="hero-art">
          <!-- Placeholder art: you can replace with project photo -->
          <div class="card placeholder">Before / After<br>project photos</div>
        </div>
      </div>
    </section>

    <section class="services" id="services">
      <div class="container">
        <h2>Our Services</h2>
        <p class="section-intro">From precision installation to long-lasting protection and hygiene-focused treatments.</p>
        <div class="grid grid-3">
          <article class="service">
            <h3>Tile Installation</h3>
            <p>Precision installation of ceramic, porcelain, natural stone and mosaics with proper substrates and waterproofing.</p>
          </article>
          <article class="service">
            <h3>Cleaning & Restoration</h3>
            <p>Deep cleaning, stain removal and polishing to restore tiles to near-new condition.</p>
          </article>
          <article class="service">
            <h3>Sealing & Purification</h3>
            <p>Breathable sealants, waterproofing and antimicrobial surface treatments for healthier spaces.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="projects" id="projects">
      <div class="container">
        <h2>Projects</h2>
        <p class="section-intro">Selected before & afters and commercial installations.</p>
        <div class="grid grid-3">
          <figure class="project-card">
            <div class="proj-img placeholder">Project Photo</div>
            <figcaption>
              <strong>Hotel Lobby — Lagos</strong>
              <p>Full floor restoration and antimicrobial sealing.</p>
            </figcaption>
          </figure>

          <figure class="project-card">
            <div class="proj-img placeholder">Project Photo</div>
            <figcaption>
              <strong>Residential Renovation — Abuja</strong>
              <p>Porcelain installation and grout recolor.</p>
            </figcaption>
          </figure>

          <figure class="project-card">
            <div class="proj-img placeholder">Project Photo</div>
            <figcaption>
              <strong>Clinic — Port Harcourt</strong>
              <p>Tile installation with hospital-grade purification treatment.</p>
            </figcaption>
          </figure>
        </div>
      </div>
    </section>

    <section class="about" id="about">
      <div class="container">
        <h2>About Us</h2>
        <p>Purifying Tiler Nigeria Limited blends certified tiling craft with eco-friendly cleaning and antimicrobial solutions to deliver durable, hygienic tiled surfaces. We offer warranties, maintenance plans, and fast, professional project delivery.</p>
        <ul class="bullets">
          <li>Certified installers & workmanship warranty</li>
          <li>Antimicrobial purification & grout protection</li>
          <li>Eco-friendly products & low VOC sealants</li>
        </ul>
      </div>
    </section>

    <section class="contact" id="contact">
      <div class="container">
        <h2>Contact & Request a Quote</h2>
        <div class="contact-grid">
          <div class="contact-info">
            <p>Request a free site survey and quote. We serve Lagos, Abuja, Port Harcourt and surrounding areas.</p>
            <ul>
              <li><strong>Email:</strong> info@purifyingtiler.ng (replace with your email)</li>
              <li><strong>Phone:</strong> +234 800 000 0000 (replace with your phone)</li>
            </ul>
            <p><em>Prefer a fast response? WhatsApp works too — include number on the site.</em></p>
          </div>

          <form class="contact-form" method="POST" action="https://formspree.io/f/{your-id}">
            <!-- Replace {your-id} with your Formspree form ID, or change action to mailto: or backend endpoint -->
            <label>
              <span>Your name</span>
              <input type="text" name="name" required>
            </label>
            <label>
              <span>Email</span>
              <input type="email" name="email" required>
            </label>
            <label>
              <span>Phone</span>
              <input type="tel" name="phone">
            </label>
            <label>
              <span>Message / Project details</span>
              <textarea name="message" rows="5" required></textarea>
            </label>
            <button type="submit" class="btn btn-primary">Send request</button>
            <p class="form-note">Note: replace the form action with your Formspree endpoint or server-side handler.</p>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container">
      <p>&copy; <span id="year"></span> Purifying Tiler Nigeria Limited — All rights reserved.</p>
      <p class="small">Registered in Nigeria. Warranty and service terms available on request.</p>
    </div>
  </footer>

  <script>
    // Small script: year + mobile nav toggle
    document.getElementById('year').textContent = new Date().getFullYear();
    const navToggle = document.querySelector('.nav-toggle');
    const navList = document.getElementById('nav-list');
    navToggle.addEventListener('click', () => {
      const expanded = navToggle.getAttribute('aria-expanded') === 'true';
      navToggle.setAttribute('aria-expanded', String(!expanded));
      navList.classList.toggle('open');
    });
  </script>
</body>
</html>
