# Ex01 Portfolio
## Date:24.07.26

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
```
html

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Nandhitha S— Interactive Portfolio</title>
  <link rel="stylesheet" href="style.css">
  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>

  <!-- Background Animated Orbs -->
  <div class="bg-orb orb-1"></div>
  <div class="bg-orb orb-2"></div>

  <!-- Navbar -->
  <nav class="navbar">
    <a href="#" class="logo"><span class="gradient-text">Nandhitha</span>.dev</a>
    <ul class="nav-links">
      <li><a href="#about">About</a></li>
      <li><a href="#projects">Projects</a></li>
      <li><a href="#skills">Skills</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <button id="theme-toggle" class="theme-btn" aria-label="Toggle Theme">
      <i class="fa-solid fa-moon"></i>
    </button>
  </nav>

  <!-- Hero Section -->
  <section class="hero" id="about">
    <div class="hero-content">
      <div class="hero-text">
        <h1>NANDHITHA SEKKIZHAR</h1>
        <div class="badge">✨ Available for freelance work</div>
        <h1>Creative <span class="gradient-text">Developer</span> & Visual Designer</h1>
        <p class="subtitle">I craft high-performance, interactive, and beautifully designed web experiences that bring ideas to life.</p>
        <div class="hero-btns">
          <a href="#projects" class="btn primary-btn">Explore Work <i class="fa-solid fa-arrow-right"></i></a>
          <a href="#contact" class="btn secondary-btn">Let's Talk</a>
        </div>
      </div>
      <div class="hero-image-wrapper">
        <div class="image-glow"></div>
        <img src="image.jpg"  class="hero-img">
      </div>
    </div>
  </section>

  <!-- Skills Section -->
  <section id="skills" class="skills-section">
    <h2 class="section-title">Technical <span class="gradient-text">Toolkit</span></h2>
    <div class="skills-container">
      <div class="skill-chip"><i class="fa-brands fa-js"></i> JavaScript (ES6+)</div>
      <div class="skill-chip"><i class="fa-brands fa-react"></i> React.js</div>
      <div class="skill-chip"><i class="fa-brands fa-html5"></i> HTML5 / CSS3</div>
      <div class="skill-chip"><i class="fa-solid fa-wind"></i> Tailwind CSS</div>
      <div class="skill-chip"><i class="fa-brands fa-figma"></i> UI/UX Design</div>
      <div class="skill-chip"><i class="fa-brands fa-node-js"></i> Node.js</div>
    </div>
  </section>

  <!-- Projects Section with Interactive Filters -->
  <section id="projects" class="projects">
    <h2 class="section-title">Featured <span class="gradient-text">Projects</span></h2>
    
    <!-- Filter Tabs -->
    <div class="filter-tabs">
      <button class="filter-btn active" data-filter="all">All</button>
      <button class="filter-btn" data-filter="web">Web Apps</button>
      <button class="filter-btn" data-filter="design">UI/UX Design</button>
    </div>

    <div class="project-grid">
      <!-- Card 1 -->
      <div class="project-card" data-category="web">
        <div class="card-img-container">
          <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=600&q=80" alt="Project 1">
          <div class="card-overlay">
            <a href="#" class="icon-btn"><i class="fa-solid fa-arrow-up-right-from-square"></i></a>
          </div>
        </div>
        <div class="project-info">
          <span class="tag">Web App</span>
          <h3>Analytics Dashboard</h3>
          <p>Real-time data visualization tool with custom dark mode charts.</p>
        </div>
      </div>

      <!-- Card 2 -->
      <div class="project-card" data-category="design">
        <div class="card-img-container">
          <img src="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&w=600&q=80" alt="Project 2">
          <div class="card-overlay">
            <a href="#" class="icon-btn"><i class="fa-solid fa-arrow-up-right-from-square"></i></a>
          </div>
        </div>
        <div class="project-info">
          <span class="tag">UI/UX Design</span>
          <h3>Neon Crypto Wallet</h3>
          <p>Mobile web app interface design tailored for modern crypto assets.</p>
        </div>
      </div>

      <!-- Card 3 -->
      <div class="project-card" data-category="web">
        <div class="card-img-container">
          <img src="https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?auto=format&fit=crop&w=600&q=80" alt="Project 3">
          <div class="card-overlay">
            <a href="#" class="icon-btn"><i class="fa-solid fa-arrow-up-right-from-square"></i></a>
          </div>
        </div>
        <div class="project-info">
          <span class="tag">Web App</span>
          <h3>AI Studio Suite</h3>
          <p>Generative art platform interface with integrated canvas controls.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Interactive Contact Section -->
  <section id="contact" class="contact">
    <h2 class="section-title">Let's <span class="gradient-text">Connect</span></h2>
    <p>Got a project idea or just want to chat? Drop a message!</p>
    
    <form class="contact-form" id="portfolio-form">
      <div class="input-group">
        <input type="text" id="name" placeholder="Your Name" required>
      </div>
      <div class="input-group">
        <input type="email" id="email" placeholder="Your Email" required>
      </div>
      <div class="input-group">
        <textarea id="message" rows="5" placeholder="Your Message" required></textarea>
      </div>
      <button type="submit" class="btn primary-btn full-width">
        <span>Send Message</span> <i class="fa-solid fa-paper-plane"></i>
      </button>
    </form>
  </section>

  <!-- Notification Toast -->
  <div id="toast" class="toast">Message sent successfully! 🚀</div>

  

  <script src="script.js"></script>
</body>
</html>
css

/* --- Root Color Variables --- */
:root {
  --bg-color: #0b0f19;
  --surface-color: #131b2e;
  --surface-hover: #1c2845;
  --text-main: #f8fafc;
  --text-muted: #94a3b8;
  --border-color: rgba(255, 255, 255, 0.08);
  
  /* Neon Gradient Accents */
  --primary-gradient: linear-gradient(135deg, #6366f1 0%, #a855f7 50%, #ec4899 100%);
  --accent-cyan: #06b6d4;
  --accent-pink: #ec4899;
  --accent-purple: #8b5cf6;
  --glow-shadow: 0 0 25px rgba(168, 85, 247, 0.35);
}

/* Light Theme Variables */
[data-theme="light"] {
  --bg-color: #f8fafc;
  --surface-color: #ffffff;
  --surface-hover: #f1f5f9;
  --text-main: #0f172a;
  --text-muted: #64748b;
  --border-color: rgba(0, 0, 0, 0.08);
  --glow-shadow: 0 10px 25px rgba(99, 102, 241, 0.15);
}

/* Reset & Setup */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  background-color: var(--bg-color);
  color: var(--text-main);
  transition: background-color 0.3s, color 0.3s;
  overflow-x: hidden;
  position: relative;
}

/* Background Glowing Orbs */
.bg-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(120px);
  z-index: -1;
  opacity: 0.4;
}
.orb-1 {
  width: 350px;
  height: 350px;
  background: var(--accent-purple);
  top: -50px;
  left: -50px;
}
.orb-2 {
  width: 300px;
  height: 300px;
  background: var(--accent-cyan);
  top: 600px;
  right: -50px;
}

/* Typography & Helpers */
.gradient-text {
  background: var(--primary-gradient);
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.section-title {
  font-size: 2.2rem;
  text-align: center;
  margin-bottom: 2rem;
}

/* Navbar */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.2rem 8%;
  background: rgba(19, 27, 46, 0.7);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border-color);
  position: sticky;
  top: 0;
  z-index: 100;
}

.logo {
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--text-main);
  text-decoration: none;
}

.nav-links {
  display: flex;
  list-style: none;
  gap: 2rem;
}

.nav-links a {
  color: var(--text-muted);
  text-decoration: none;
  font-weight: 500;
  transition: color 0.2s;
}

.nav-links a:hover {
  color: var(--accent-cyan);
}

.theme-btn {
  background: var(--surface-color);
  border: 1px solid var(--border-color);
  color: var(--text-main);
  padding: 0.6rem 0.8rem;
  border-radius: 50%;
  cursor: pointer;
  transition: transform 0.2s;
}

.theme-btn:hover {
  transform: scale(1.1);
}

/* Hero Section */
.hero {
  padding: 6rem 8% 4rem;
  display: flex;
  justify-content: center;
}

.hero-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 4rem;
  max-width: 1100px;
}

.badge {
  display: inline-block;
  padding: 0.4rem 1rem;
  background: rgba(168, 85, 247, 0.1);
  border: 1px solid rgba(168, 85, 247, 0.3);
  color: var(--accent-pink);
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 1rem;
}

.hero-text h1 {
  font-size: 3.2rem;
  line-height: 1.15;
  margin-bottom: 1rem;
}

.subtitle {
  color: var(--text-muted);
  font-size: 1.1rem;
  margin-bottom: 2rem;
  max-width: 500px;
}

.hero-btns {
  display: flex;
  gap: 1rem;
}

.btn {
  padding: 0.8rem 1.6rem;
  border-radius: 30px;
  text-decoration: none;
  font-weight: 600;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
  cursor: pointer;
  border: none;
}

.primary-btn {
  background: var(--primary-gradient);
  color: #fff;
  box-shadow: var(--glow-shadow);
}

.primary-btn:hover {
  transform: translateY(-2px);
  filter: brightness(1.1);
}

.secondary-btn {
  background: var(--surface-color);
  color: var(--text-main);
  border: 1px solid var(--border-color);
}

.secondary-btn:hover {
  background: var(--surface-hover);
}

.hero-image-wrapper {
  position: relative;
}

.hero-img {
  width: 320px;
  height: 320px;
  border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%;
  object-fit: cover;
  animation: morphing 8s ease-in-out infinite;
  box-shadow: var(--glow-shadow);
}

@keyframes morphing {
  0% { border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%; }
  50% { border-radius: 70% 30% 30% 70% / 70% 70% 30% 30%; }
  100% { border-radius: 30% 70% 70% 30% / 30% 30% 70% 70%; }
}

/* Skills Chips */
.skills-section {
  padding: 3rem 8%;
}

.skills-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
  max-width: 800px;
  margin: 0 auto;
}

.skill-chip {
  background: var(--surface-color);
  border: 1px solid var(--border-color);
  padding: 0.6rem 1.2rem;
  border-radius: 20px;
  font-weight: 500;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  transition: transform 0.2s, border-color 0.2s;
}

.skill-chip:hover {
  transform: translateY(-3px);
  border-color: var(--accent-cyan);
}

.skill-chip i {
  color: var(--accent-cyan);
}

/* Projects & Filter Tabs */
.projects {
  padding: 5rem 8%;
}

.filter-tabs {
  display: flex;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 2.5rem;
}

.filter-btn {
  background: var(--surface-color);
  border: 1px solid var(--border-color);
  color: var(--text-muted);
  padding: 0.5rem 1.2rem;
  border-radius: 20px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.2s;
}

.filter-btn.active, .filter-btn:hover {
  background: var(--primary-gradient);
  color: #fff;
  border-color: transparent;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
  max-width: 1100px;
  margin: 0 auto;
}

.project-card {
  background: var(--surface-color);
  border: 1px solid var(--border-color);
  border-radius: 16px;
  overflow: hidden;
  transition: transform 0.3s, box-shadow 0.3s;
}

.project-card:hover {
  transform: translateY(-6px);
  box-shadow: var(--glow-shadow);
}

.card-img-container {
  position: relative;
  overflow: hidden;
  height: 200px;
}

.card-img-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.4s ease;
}

.project-card:hover .card-img-container img {
  transform: scale(1.08);
}

.card-overlay {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(11, 15, 25, 0.6);
  display: flex;
  justify-content: center;
  align-items: center;
  opacity: 0;
  transition: opacity 0.3s;
}

.project-card:hover .card-overlay {
  opacity: 1;
}

.icon-btn {
  width: 45px;
  height: 45px;
  background: #fff;
  color: #000;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
}

.project-info {
  padding: 1.5rem;
}

.tag {
  font-size: 0.75rem;
  color: var(--accent-cyan);
  text-transform: uppercase;
  font-weight: 700;
}

.project-info h3 {
  margin: 0.3rem 0;
}

.project-info p {
  color: var(--text-muted);
  font-size: 0.9rem;
}

/* Contact Form */
.contact {
  padding: 5rem 8%;
  text-align: center;
}

.contact-form {
  max-width: 500px;
  margin: 2rem auto 0;
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
}

.input-group input, .input-group textarea {
  width: 100%;
  padding: 0.9rem 1.2rem;
  background: var(--surface-color);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  color: var(--text-main);
  font-size: 1rem;
  outline: none;
  transition: border-color 0.2s;
}

.input-group input:focus, .input-group textarea:focus {
  border-color: var(--accent-purple);
}

.full-width {
  width: 100%;
  justify-content: center;
}

/* Toast Message */
.toast {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: var(--primary-gradient);
  color: #fff;
  padding: 1rem 1.5rem;
  border-radius: 12px;
  box-shadow: 0 10px 20px rgba(0,0,0,0.3);
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.3s;
  pointer-events: none;
}

.toast.show {
  opacity: 1;
  transform: translateY(0);
}

footer {
  text-align: center;
  padding: 2rem;
  color: var(--text-muted);
  border-top: 1px solid var(--border-color);
}

/* Mobile Responsiveness */
@media (max-width: 768px) {
  .hero-content {
    flex-direction: column-reverse;
    text-align: center;
  }

  .hero-text h1 {
    font-size: 2.2rem;
  }

  .nav-links {
    display: none; /* Can be expanded into a mobile burger menu */
  }
}
```

## OUTPUT

![alt text](<pro1/Screenshot 2026-07-24 141544.png>)
## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
