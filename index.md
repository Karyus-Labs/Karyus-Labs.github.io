---
layout: page
title: ""
permalink: /
---

{% assign cessna_post = site.posts | where_exp: "item", "item.path contains 'cessna182'" | first %}
{% assign weather_post = site.posts | where_exp: "item", "item.path contains 'weather-report'" | first %}
{% assign arbitrage_post = site.posts | where: "slug", "ecommerce-arbitrage-monitor" | first %}

<section id="home" class="one-page-section" style="text-align: center;">
  <div class="hero-manifesto">
    <h1 class="glitch-text">KARYUS LABS</h1>
    <p class="subtitle">Flight Dynamics | Engineering Software | Data</p>
    
    <div class="mission-statement" style="max-width: 750px; margin: 3rem auto; font-size: 1.2rem; color: #fff; opacity: 0.9; line-height: 1.6;">
      Karyus Labs is where I publish my personal engineering projects.
    </div>

    <div class="tech-grid" style="display: flex; gap: 20px; justify-content: center; margin-bottom: 4rem; flex-wrap: wrap;">
      <div class="tech-item">
        <i class="fas fa-microchip"></i>
        <span>Automation</span>
      </div>
      <div class="tech-item">
        <i class="fas fa-wind"></i>
        <span>Flight Dynamics</span>
      </div>
      <div class="tech-item">
        <i class="fas fa-database"></i>
        <span>Data</span>
      </div>
    </div>

    <a href="#projects" class="futuristic-btn">See the projects</a>
  </div>
</section>

<section id="about" class="one-page-section">
  <h2 class="section-title">About me</h2>
  
  <div class="engineer-container" style="display: flex; gap: 40px; align-items: center; flex-wrap: wrap; max-width: 950px;">
    
    <div class="engineer-photo" style="flex: 0 0 320px; margin: 0 auto;">
      <img src="{{ '/assets/images/renato-aero.jpeg' | relative_url }}" alt="Renato with an EESC-USP AeroDesign aircraft" style="width: 100%; height: auto; object-fit: cover; border-radius: 8px; border: 2px solid rgba(0, 212, 255, 0.3); box-shadow: 0 0 20px rgba(0, 212, 255, 0.1); filter: grayscale(20%) contrast(110%);">
    </div>

    <div style="flex: 1; min-width: 320px; line-height: 1.6; font-size: 1rem;">
      <p class="highlight-text" style="margin-top: 0;">Renato de Carvalho Martins Filho | Aeronautical engineering student</p>
      <p>I'm in a double degree between <strong>EESC-USP</strong> (Brazil) and <strong>Centrale Méditerranée</strong> (France). In 2026 I interned at <strong>Embraer</strong>, in a software tools team that helps engineers keep track of aircraft software requirements.</p>

      <h3 style="margin-top: 2rem;">What I've worked on</h3>
      <ul class="tech-list" style="padding-left: 1.2rem;">
        <li style="margin-bottom: 0.8rem;"><strong>Flight mechanics:</strong> stability and control analysis with XFLR5, AVL and MATLAB/Simulink for the EESC-USP AeroDesign team.</li>
        <li style="margin-bottom: 0.8rem;"><strong>Drone flight:</strong> leading a five-person team at Centrale working toward autonomous flight with OptiTrack motion capture.</li>
        <li style="margin-bottom: 0.8rem;"><strong>Software and data:</strong> data collection and NLP with Python, Node.js and MongoDB.</li>
        <li><strong>Sponsorship:</strong> elected Sponsorship Director of EESC-USP AeroDesign. My department brought in 17 partners.</li>
      </ul>
    </div>
    
  </div>
</section>

<section id="research" class="one-page-section">
  <h2 class="section-title">Research</h2>
  <div class="content-block">
    <div style="margin-bottom: 2.5rem;">
      <h3 style="color: #00D4FF; margin-bottom: 0.5rem;">Autonomous drone flight (Centrale Méditerranée)</h3>
      <p>A student project with a DJI RoboMaster TT in a flight arena. OptiTrack cameras measure the position of the drone, and a Python program sends the commands over Wi-Fi. The flight software has been bench-tested. Closed-loop flight is the next step.</p>
    </div>

    <div style="margin-bottom: 2.5rem;">
      <h3 style="color: #00D4FF; margin-bottom: 0.5rem;">Consumer complaints and NLP (PICME, ICMC-USP)</h3>
      <p>I collected more than <strong>140,000 complaints</strong> about 20 car brands from Reclame Aqui, a Brazilian complaints website, and built a Python pipeline that groups them by topic.</p>
    </div>

    <div style="margin-bottom: 2.5rem;">
      <h3 style="color: #00D4FF; margin-bottom: 0.5rem;">Graph algorithms (PICME, ICMC-USP)</h3>
      <p>A one-year research project on graph algorithms and their complexity, with a CNPq grant. PICME is run by IMPA and CNPq.</p>
    </div>

    <div style="margin-bottom: 2.5rem;">
      <h3 style="color: #00D4FF; margin-bottom: 0.5rem;">ActInSpace 2026, 3rd place in Toulon</h3>
      <p>A 24-hour hackathon organised by CNES and ESA. I coordinated a team of four on a Thales Alenia Space challenge about computing in orbit. We proposed thin-film solar cells built into the hull of orbital data centres.</p>
    </div>

  </div>
</section>

<section id="projects" class="one-page-section">
  <h2 class="section-title">Projects</h2>
  <div class="project-grid-compact">
    
    <div class="project-card-mini">
      <div class="card-image">
        <img src="{{ '/assets/images/cessna182-photo.png' | relative_url }}" alt="Cessna 182 Simulation">
      </div>
      <div class="card-content">
        <h3>Cessna 182 flight simulator</h3>
        <p>A nonlinear 3-DOF model of the longitudinal motion in MATLAB/Simulink, compared with the linear model. Group project at EESC-USP, 2025.</p>
        <div style="display: flex; gap: 20px;">
          <a href="{{ cessna_post.url | relative_url }}" class="compact-link">Read more</a>
          <a href="https://github.com/Karyus-Labs/cessna182-nonlinear-simulator" target="_blank" class="compact-link">Code</a>
        </div>
      </div>
    </div>

    <div class="project-card-mini">
      <div class="card-image">
        <img src="https://raw.githubusercontent.com/Karyus-Labs/Karyus-Labs.github.io/1700f9bcc63828900708d4f3b11989d727c51c93/assets/images/ambmet-pipeline.png" alt="Weather maps to PowerPoint report">
      </div>
      <div class="card-content">
        <h3>Automated weather report</h3>
        <p>A Python app that downloads weather maps and puts them in a PowerPoint report. A manual task of 1 to 2 hours now takes a few clicks.</p>
        <a href="{{ weather_post.url | relative_url }}" class="compact-link">Read more</a>
      </div>
    </div>

    <div class="project-card-mini">
      <div class="card-image">
        <img src="{{ '/assets/images/arbitrage-monitor.png' | relative_url }}" alt="Illustration of the listing monitor">
      </div>
      <div class="card-content">
        <h3>Listing alerts for Mercado Livre</h3>
        <p>A small Node.js app that checks a search on Mercado Livre, saves the listings in MongoDB and sends the new ones to Discord.</p>
        <a href="{{ arbitrage_post.url | relative_url }}" class="compact-link">Read more</a>
      </div>
    </div>

  </div>
</section>

<section id="contact" class="one-page-section">
  <h2 class="section-title">Contact</h2>
  <div class="contact-grid">
    <div class="contact-info">
      <p style="margin-bottom: 1rem; color: #00D4FF;"><strong>Looking for:</strong> <span style="color: #fff;">an internship of 2 to 6 months, from June 2027</span></p>
      <p>I'm interested in aircraft certification, embedded systems and AI applied to engineering.</p>
      
      <div style="margin-top: 2rem; display: flex; gap: 20px; align-items: center; flex-wrap: wrap;">
        <a href="mailto:renato.de_carvalho_martins_filho@centrale-med.fr" class="futuristic-btn" style="background: transparent; border: 1px solid #00D4FF;">
          Email
        </a>
        <a href="https://linkedin.com/in/renato-cm-filho" target="_blank" class="futuristic-btn">
          LinkedIn
        </a>
      </div>
    </div>
  </div>
</section>

<style>
  .content-block, .contact-info {
    max-width: 750px; 
    line-height: 1.6;
  }
  .contact-info {
    font-size: 1.1rem; 
  }
  .project-grid-compact {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 400px)); 
    gap: 30px;
    justify-content: start;
  }
  .project-card-mini {
    background: rgba(255, 255, 255, 0.03);
    border: 1px solid rgba(0, 212, 255, 0.2);
    border-radius: 6px;
    overflow: hidden;
    transition: 0.3s ease;
    display: flex;
    flex-direction: column;
    height: 100%;
  }
  .project-card-mini:hover {
    border-color: #00D4FF;
    transform: translateY(-5px);
    box-shadow: 0 10px 30px rgba(0, 212, 255, 0.1);
  }
  .card-image img {
    width: 100%;
    height: 220px;
    object-fit: cover;
    opacity: 0.8;
    border-bottom: 1px solid rgba(0, 212, 255, 0.1);
  }
  .card-content {
    padding: 1.5rem;
    display: flex;
    flex-direction: column;
    flex-grow: 1;
  }
  .card-content h3 {
    color: #00D4FF;
    margin-bottom: 0.5rem;
    font-size: 1.15rem;
    letter-spacing: 0.5px;
  }
  .card-content p {
    font-size: 0.9rem;
    line-height: 1.5;
    margin-bottom: 1.5rem;
    color: #E0E0E0;
    flex-grow: 1;
  }
  .compact-link {
    color: #00D4FF;
    text-decoration: none;
    font-weight: 600;
    font-size: 0.85rem;
    text-transform: uppercase;
    letter-spacing: 1px;
    align-self: flex-start;
  }
</style>
