---
layout: page
title: ""
permalink: /
---

{% assign cessna_post = site.posts | where_exp: "item", "item.path contains 'cessna182'" | first %}
{% assign weather_post = site.posts | where_exp: "item", "item.path contains 'weather-report'" | first %}
{% assign drone_post = site.posts | where_exp: "item", "item.path contains 'drone-flight-control'" | first %}
{% assign arbitrage_post = site.posts | where: "slug", "ecommerce-arbitrage-monitor" | first %}

<section id="home" class="one-page-section" style="text-align: center;">
  <div class="hero-manifesto">
    <h1 class="glitch-text">KARYUS LABS</h1>
    <p class="subtitle">Flight Dynamics | Engineering Software | Data</p>

    <div class="mission-statement" style="max-width: 750px; margin: 3rem auto; font-size: 1.2rem; color: #fff; opacity: 0.9; line-height: 1.6;">
      I'm Renato, an aeronautical engineering student who also works on software. I interned at <strong>Embraer</strong> on tools for aircraft software requirements, and I now lead a student project on autonomous drone flight.
    </div>

    <div class="tech-grid" style="display: flex; gap: 20px; justify-content: center; margin-bottom: 3rem; flex-wrap: wrap;">
      <div class="tech-item">
        <i class="fas fa-calendar-alt"></i>
        <span>Looking for an internship of 2 to 6 months, from June 2027</span>
      </div>
    </div>

    <div class="hero-buttons">
      <a href="#experience" class="futuristic-btn">See my experience</a>
      <a href="#contact" class="futuristic-btn" style="background: transparent; border: 1px solid #00D4FF;">Contact me</a>
    </div>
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
      <p>I'm in a double degree between <strong>EESC-USP</strong> (Brazil) and <strong>Centrale Méditerranée</strong> (France). Most of my work so far mixes aeronautics and software.</p>
      <p>I'd like to work on aircraft certification and understand how authorities like ANAC and EASA decide that an aircraft is safe to fly. I'm also interested in embedded systems and in AI applied to engineering.</p>

      <h3 style="margin-top: 2rem;">Tools and languages</h3>
      <ul class="tech-list" style="padding-left: 1.2rem;">
        <li style="margin-bottom: 0.8rem;"><strong>Aeronautics:</strong> MATLAB/Simulink, XFLR5, AVL</li>
        <li style="margin-bottom: 0.8rem;"><strong>Software:</strong> Python, Java, SQL, Git</li>
        <li style="margin-bottom: 0.8rem;"><strong>Requirements:</strong> IBM DOORS, ReqIF</li>
        <li><strong>Languages:</strong> Portuguese (native), French (B2), English (professional working proficiency)</li>
      </ul>
    </div>
    
  </div>
</section>

<section id="experience" class="one-page-section">
  <h2 class="section-title">Experience</h2>
  <div class="content-block">
    <div style="margin-bottom: 2.5rem;">
      <h3 style="color: #00D4FF; margin-bottom: 0.5rem;">Embraer, Winter Job internship</h3>
      <p class="entry-meta">Intern, software tools team | São José dos Campos, Brazil | July to August 2026</p>
      <p>The team builds internal tools for engineers. I worked on the one that keeps track of aircraft software requirements.</p>
      <p>With guidance from my supervisor, I built a prototype that transfers requirements out of IBM DOORS using ReqIF, an open standard. The results matched the existing method on all <strong>3,014 items</strong> compared. It ran in a test environment, not in production.</p>
      <p>I also investigated two bugs that had been open for months. I fixed one, and the fix was merged into the team's code. The other came from a limitation outside the tool.</p>
    </div>

    <div style="margin-bottom: 2.5rem;">
      <h3 style="color: #00D4FF; margin-bottom: 0.5rem;">Drone flight control, Centrale Méditerranée</h3>
      <p class="entry-meta">Student project lead, team of five | Marseille, France | February 2026 to present</p>
      <p>We are working toward autonomous flight of a DJI RoboMaster TT. OptiTrack cameras measure the position of the drone, and a Python program sends the commands over Wi-Fi.</p>
      <p>The flight software has been bench-tested with commands sent at 25 Hz. In simulation, the controller stays within about <strong>2 cm</strong> of the path along the sides of a 1 m square. In December 2026, the drone flew a 1 m square on its own in 6 flights (7 laps), always within 10 cm of the path. It also avoided obstacles in flight, first virtual ones and then real ones, including one that moved and was tracked by OptiTrack. The next step is the final demonstration, planned for January 2027.</p>
      <a href="{{ drone_post.url | relative_url }}" class="compact-link">Read more</a>
    </div>

    <div style="margin-bottom: 2.5rem;">
      <h3 style="color: #00D4FF; margin-bottom: 0.5rem;">EESC-USP AeroDesign</h3>
      <p class="entry-meta">Stability and control, March 2023 to April 2025 | Sponsorship Director, December 2024 to November 2025</p>
      <p>The team designs and builds radio-controlled aircraft for the SAE AeroDesign competitions. I analysed stability with XFLR5 and AVL, simulated the flight in MATLAB/Simulink and compared the results with flight telemetry. In 2024 the team finished <strong>2nd</strong> in the Regular Class at SAE Brasil.</p>
      <p>I was then elected Sponsorship Director. My department brought in <strong>17 partners</strong>.</p>
    </div>

  </div>
</section>

<section id="projects" class="one-page-section">
  <h2 class="section-title">Projects</h2>
  <p>Karyus Labs is where I publish my engineering projects.</p>
  <div class="project-grid-compact">
    
    <div class="project-card-mini">
      <div class="card-image">
        <img loading="lazy" src="{{ '/assets/images/cessna182-photo.png' | relative_url }}" alt="Cessna 182 Simulation">
      </div>
      <div class="card-content">
        <h3>Cessna 182 flight simulator</h3>
        <p>How far does the linear model drift from the nonlinear one? We compared both in MATLAB/Simulink. The slow oscillation has a period of about 49 s in the nonlinear model and 44 s in the linear one. Group project at EESC-USP, 2025. I worked on the modelling.</p>
        <div style="display: flex; gap: 20px;">
          <a href="{{ cessna_post.url | relative_url }}" class="compact-link">Read more</a>
          <a href="https://github.com/Karyus-Labs/cessna182-nonlinear-simulator" target="_blank" class="compact-link">Code</a>
        </div>
      </div>
    </div>

    <div class="project-card-mini">
      <div class="card-image">
        <img loading="lazy" src="{{ '/assets/images/weather-report.png' | relative_url }}" alt="Weather maps to PowerPoint report">
      </div>
      <div class="card-content">
        <h3>Automated weather report</h3>
        <p>A consultancy spent 1 to 2 hours on each weather report, copying maps into PowerPoint by hand. I wrote a Python app that downloads the maps and fills in the slides. It now takes a few clicks.</p>
        <a href="{{ weather_post.url | relative_url }}" class="compact-link">Read more</a>
      </div>
    </div>

    <div class="project-card-mini">
      <div class="card-image">
        <img loading="lazy" src="{{ '/assets/images/arbitrage-monitor.png' | relative_url }}" alt="Illustration of the listing monitor">
      </div>
      <div class="card-content">
        <h3>Listing alerts for Mercado Livre</h3>
        <p>A small Node.js app that checks a search on Mercado Livre, saves the listings in MongoDB and sends the new ones to Discord.</p>
        <a href="{{ arbitrage_post.url | relative_url }}" class="compact-link">Read more</a>
      </div>
    </div>

  </div>
</section>

<section id="research" class="one-page-section">
  <h2 class="section-title">Research and hackathons</h2>
  <div class="content-block">
    <div style="margin-bottom: 2.5rem;">
      <h3 style="color: #00D4FF; margin-bottom: 0.5rem;">HackSEA 2024, 1st place (Embraer and EESC-USP)</h3>
      <p>A 24-hour challenge on cooling the electric motors of eVTOL aircraft. Our team of five proposed a cooling concept, judged by engineers from Embraer and Eve. I contributed ideas to the design.</p>
    </div>

    <div style="margin-bottom: 2.5rem;">
      <h3 style="color: #00D4FF; margin-bottom: 0.5rem;">ActInSpace 2026, 3rd place in Toulon (Thales Alenia Space challenge)</h3>
      <p>A 24-hour hackathon organised by CNES and ESA. I coordinated a team of four on a challenge about computing in orbit. We proposed thin-film solar cells built into the hull of orbital data centres.</p>
    </div>

    <div style="margin-bottom: 2.5rem;">
      <h3 style="color: #00D4FF; margin-bottom: 0.5rem;">Consumer complaints and NLP (PICME, ICMC-USP)</h3>
      <p>I collected more than <strong>140,000 complaints</strong> about 20 car brands from Reclame Aqui, a Brazilian complaints website, and built a Python pipeline that groups them by topic.</p>
      <p>Before that, I spent a year studying graph algorithms and their complexity, with a CNPq grant. PICME is a research programme run by IMPA and CNPq.</p>
    </div>

  </div>
</section>

<section id="contact" class="one-page-section">
  <h2 class="section-title">Contact</h2>
  <div class="contact-grid">
    <div class="contact-info">
      <p style="margin-bottom: 1rem; color: #00D4FF;"><strong>Looking for:</strong> <span style="color: #fff;">an internship of 2 to 6 months, from June 2027</span></p>
      <p>I'm interested in aircraft certification, embedded systems and AI applied to engineering. My detailed background is on LinkedIn.</p>
      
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
  .hero-manifesto .glitch-text {
    font-size: clamp(2.5rem, 7vw, 5.5rem);
    letter-spacing: 0.11em;
  }
  .hero-buttons {
    display: flex;
    gap: 20px;
    justify-content: center;
    flex-wrap: wrap;
  }
  .one-page-section p.entry-meta {
    font-size: 0.9rem;
    color: #8ba29a;
    margin-bottom: 1rem;
  }
  .content-block p {
    margin-bottom: 1rem;
  }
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
