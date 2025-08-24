<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
const date = new Date().getFullYear();

const showScrollTop = ref(false);
const handleScroll = () => {
  showScrollTop.value = window.scrollY > 200;
};
const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' });
};
onMounted(() => {
  window.addEventListener('scroll', handleScroll);
});
onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>

<template>
  <div class="portfolio-container">
    <header class="portfolio-header">
      <div class="profile-img-wrapper">
        <img src="/rezaie.jpg" class="profile-img" alt="Profile" />
      </div>
      <h1>Hafizullah Rezaie</h1>
      <h2>Web Developer | Master of Computer Science</h2>
    </header>
    <nav class="portfolio-nav">
      <a href="#about">About Me</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#education">Education</a>
      <a href="#contact">Contact</a>
    </nav>
    <main>
      <section id="about" class="portfolio-section card">
        <h3>About Me</h3>
        <p>
          I am Hafizullah Rezaie, a passionate full stack web developer with 5+ years of experience building modern,
          scalable web applications. I love solving complex problems, collaborating in agile teams, and learning new
          technologies.
        </p>
      </section>
      <section id="experience" class="portfolio-section card timeline">
        <h3>Work Experience</h3>
        <div class="timeline-list">
          <div class="timeline-item">
            <span class="timeline-date">08/2025 – Present</span>
            <div class="timeline-content">
              <strong>Software Developer</strong> at SIMUFORM Search Solutions GmbH<br>
              Development and maintenance of web-based applications
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">02/2025 – 07/2025</span>
            <div class="timeline-content">
              <strong>Working Student Software Developer</strong> at SIMUFORM Search Solutions GmbH
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">05/2024 – 07/2024</span>
            <div class="timeline-content">
              <strong>ICT-Support Volunteer</strong> at EM-2024 Dortmund<br>
              Setup and maintenance of IT systems, troubleshooting, technical support for participants and staff
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">01/2020 – 08/2021</span>
            <div class="timeline-content">
              <strong>Software Developer</strong> at OSRA (Kabul, Afghanistan)<br>
              Web applications for data collection in social research projects
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">01/2019 – 12/2019</span>
            <div class="timeline-content">
              <strong>Web Developer</strong> at Afghan United Bank (Kabul, Afghanistan)<br>
              Program testing and web application development
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">04/2018 – 12/2018</span>
            <div class="timeline-content">
              <strong>IT Assistant</strong> at IT-Competence Center (Kabul, Afghanistan)<br>
              IT systems setup, maintenance, troubleshooting
            </div>
          </div>
        </div>
      </section>
      <section id="skills" class="portfolio-section card">
        <h3>Skills</h3>
        <div class="skills-badges">
          <span class="badge">Vue.js</span>
          <span class="badge">JavaScript</span>
          <span class="badge">TypeScript</span>
          <span class="badge">HTML5</span>
          <span class="badge">CSS3</span>
          <span class="badge">Vite</span>
          <span class="badge">Node.js</span>
          <span class="badge">Nuxt.js</span>
          <span class="badge">PHP</span>
          <span class="badge">Laravel</span>
          <span class="badge">Python</span>
          <span class="badge">SQL</span>
          <span class="badge">REST APIs</span>
          <span class="badge">Git</span>
          <span class="badge">GitHub</span>
          <span class="badge">Agile</span>
          <span class="badge">Scrum</span>
          <span class="badge">Docker</span>
        </div>
      </section>
      <section id="projects" class="portfolio-section card">
        <h3>Projects</h3>
        <div class="project-list">
          <div class="project-card">
            <h4>Restaurant Management System</h4>
            <p><strong>Tech:</strong> Laravel, jQuery, HTML, CSS, Materialize CSS, MySQL</p>
            <p>System for managing orders and reservations.</p>
          </div>
          <div class="project-card">
            <h4>Swimming Pool Management System</h4>
            <p><strong>Tech:</strong> Laravel, jQuery, HTML, CSS, Materialize CSS, MySQL</p>
            <p>Management of bookings, memberships, and invoices.</p>
          </div>
          <div class="project-card">
            <h4>Currency Exchange Management System</h4>
            <p><strong>Tech:</strong> Laravel, jQuery, HTML, CSS, Materialize CSS, MySQL</p>
            <p>System for managing currency exchanges and customer inquiries.</p>
          </div>
          <div class="project-card">
            <h4>Order Management System for Restaurants</h4>
            <p><strong>Tech:</strong> Spring Boot, Vue.js, PostgreSQL</p>
            <p>Management of orders and inventory for restaurants.</p>
          </div>
          <div class="project-card">
            <h4>Supermarket Management System</h4>
            <p><strong>Tech:</strong> Laravel, jQuery, HTML, CSS, Materialize CSS, MySQL</p>
            <p>System for inventory management, checkout, and orders.</p>
          </div>
          <div class="project-card">
            <h4>Hotel Management System</h4>
            <p><strong>Tech:</strong> Laravel, jQuery, HTML, CSS, Materialize CSS, MySQL</p>
            <p>Web-based system for booking rooms, managing payment information, and registering customers.</p>
          </div>
          <div class="project-card">
            <h4>Park & Charge Web System</h4>
            <p><strong>Tech:</strong> Spring Boot, Vue.js, PostgreSQL (Domain Driven Design, Microservices)</p>
            <p>A platform for electric vehicle drivers to find charging stations, book and pay for charging sessions,
              while station owners can register and manage their stations. Built with domain-driven design and
              microservices architecture.</p>
          </div>
        </div>
      </section>
      <section id="education" class="portfolio-section card timeline">
    <h3 style="color: #2d8cf0;">Education</h3>
        <div class="timeline-list">
          <div class="timeline-item">
            <span class="timeline-date">09/2024 – Present</span>
            <div class="timeline-content">
              <strong>Master of Computer Science</strong>, University of Applied Sciences Dortmund
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">11/2023 – 04/2024</span>
            <div class="timeline-content">
              <strong>Telc C1 German Course</strong> for University Admission, PDL
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">10/2022 – 06/2023</span>
            <div class="timeline-content">
              <strong>B2 German Course</strong>, VHS Dortmund
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">01/2022 – 09/2022</span>
            <div class="timeline-content">
              <strong>Integration Course</strong>, Auslandsgesellschaft
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">03/2015 – 12/2018</span>
            <div class="timeline-content">
              <strong>Bachelor of Science in Informatics</strong>, Kabul Polytechnic University
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">03/2012 – 12/2014</span>
            <div class="timeline-content">
              Afghan University Entrance Qualification after 12 years of schooling
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">03/2009 – 12/2011</span>
            <div class="timeline-content">
              Graduation from Middle School - Secondary School
            </div>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">03/2002 – 12/2008</span>
            <div class="timeline-content">
              Attended Primary School in Afghanistan
            </div>
          </div>
        </div>
      </section>
      <section id="contact" class="portfolio-section card">
        <h3>Contact</h3>
        <div class="contact-info">
          <p><strong>Email:</strong> hafizullah.reazie.2016@gmail.com</p>
          <p><strong>LinkedIn:</strong> <a href="https://www.linkedin.com/in/hafizullah-rezaie-641640225"
              target="_blank">linkedin.com/in/hafizullah-rezaie</a></p>
        </div>
      </section>
    </main>
    <footer class="portfolio-footer">
      <p>&copy; {{ date }} Hafizullah Rezaie. Built with Vue.js.</p>
    </footer>
    <button v-show="showScrollTop" class="scroll-top-btn" @click="scrollToTop" aria-label="Scroll to top">
      <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="#2d8cf0" stroke-width="2"
        stroke-linecap="round" stroke-linejoin="round">
        <path d="M18 15l-6-6-6 6" />
      </svg>
    </button>
  </div>
</template>

<style scoped>
.portfolio-container {
  font-family: 'Segoe UI', Arial, sans-serif;
  background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
  min-height: 100vh;
  color: #222e3c;
}

.portfolio-header {
  text-align: center;
  padding: 2rem 1rem 1rem 1rem;
}

.portfolio-header h1 {
  margin: 0.2em 0 0.1em 0;
  font-size: 2.5em;
  color: #2d8cf0;
}

.portfolio-header h2 {
  margin: 0;
  font-size: 1.2em;
  color: #fff;
  background: #2d8cf0;
  box-shadow: 0 2px 8px rgba(45,140,240,0.08);
  display: inline-block;
  padding: 0.2em 0.8em;
  border-radius: 1em;
}

.portfolio-nav {
  display: flex;
  justify-content: center;
  gap: 2em;
  margin: 1.5em 0;
}

.portfolio-nav a {
  color: #fff;
  text-decoration: none;
  font-weight: bold;
  background: #2d8cf0;
  padding: 0.5em 1em;
  border-radius: 0.5em;
  transition: background 0.2s;
}

.portfolio-nav a:hover {
  background: #2d8cf0;
}

.portfolio-section {
  background: #fff;
  margin: 2em auto;
  padding: 2em;
  border-radius: 1em;
  max-width: 700px;
  box-shadow: 0 2px 16px rgba(45,140,240,0.08);
}

.portfolio-section h3 {
  color: #2d8cf0;
/* Timeline styles - improved */
.timeline-list {
  display: flex;
  flex-direction: column;
  gap: 1.5em;
}
.timeline-item {
  display: flex;
  align-items: center;
  gap: 1em;
  background: #f0f6ff;
  border-radius: 0.7em;
  box-shadow: 0 2px 8px rgba(45,140,240,0.07);
  padding: 1em 1.2em;
  position: relative;
}
.timeline-date {
  min-width: 110px;
  font-weight: bold;
  color: #2d8cf0;
  font-size: 1.1em;
  background: #eaf6fb;
  border-radius: 0.5em;
  padding: 0.3em 0.8em;
  margin-right: 1em;
  box-shadow: 0 1px 4px rgba(45,140,240,0.05);
}
.timeline-content {
  background: transparent;
  border-radius: 0.5em;
  padding: 0.2em 0.5em;
  flex: 1;
  color: #222e3c;
}
  margin-top: 0;
}

.portfolio-footer {
  text-align: center;
  padding: 2em 1em 1em 1em;
  color: #fff;
  opacity: 0.7;
}
</style>
