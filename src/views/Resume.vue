<script setup>

// import myCV from '../assets/CV SAHAT GOHI TUA.pdf'
// Tambahkan link file CV kamu di sini
const cvLink = "https://drive.google.com/file/d/1Dl70cwBmyNlizW_zrsYoT2sOM7nRkSov/view?usp=sharing"

const skills = [
  { name: 'Laravel', level: 80 },
  { name: 'Flutter', level: 75 },
  { name: 'Figma', level: 60 },
  { name: 'Python', level: 60 }
]

const languages = [
  { name: 'English', level: 50 },
  { name: 'Indonesia', level: 100 }
]

const experiences = [
  {
    year: 'Feb 2025 - June 2025',
    title: 'Fullstack developer - Paid internship',
    company: 'Biotech Wallah Pvt Ltd',
    desc: 'Develop high-performance web applications such as Zoom Meetings or Google Meet using Larvel 12. Work with the UI/UX team to create the web applications appearance. Work with the Quality Assurance team to test that the website runs smoothly without bugs or glitches.'
  },
  {
    year: 'SEP 2024 - JULY 2025',
    title: 'Team Lead IT mangaer - Full time',
    company: 'PT. Teknosolusi jenius',
    desc: 'As the IT team lead, I led the IT team in developing an Android app using Flutter as the frontend and Laravel 12 as the backend, and a website using Tailwind CSS as the frontend and Laravel 12 as the backend. As the team lead, I also collaborated with the UI/UX team to create designs according to client requests.'
  }
]
</script>

<template>
  <section class="resume-wrapper">
    <div class="container">
      
      <!-- HEADER -->
      <header class="header">
        <span class="badge">Portfolio Resume</span>
        <h1>Professional Summary</h1>
        <div class="header-line"></div>
        
        <!-- CTA DOWNLOAD DI HEADER -->
        <div class="cta-wrapper">
          <a :href="cvLink" download class="cta-button">
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v4"/><polyline points="7 10 12 15 17 10"/><line x1="12" y1="15" x2="12" y2="3"/></svg>
            Download Resume
          </a>
        </div>
      </header>

      <div class="content-grid">
        
        <!-- LEFT: SKILLS & LANG -->
        <aside class="sidebar">
          <div class="section-group">
            <h3>My Skills</h3>
            <div v-for="s in skills" :key="s.name" class="skill-item">
              <div class="skill-label">
                <span>{{ s.name }}</span>
                <span class="val">{{ s.level }}%</span>
              </div>
              <div class="progress-bar">
                <div class="progress-fill" :style="{ width: s.level + '%' }"></div>
              </div>
            </div>
          </div>

          <div class="section-group">
            <h3>Languages</h3>
            <div v-for="l in languages" :key="l.name" class="lang-item">
              <span>{{ l.name }}</span>
              <span class="dot-separator"></span>
              <span class="lang-level">{{ l.level === 100 ? 'Native' : 'Fluent' }}</span>
            </div>
          </div>
        </aside>

        <!-- CENTER: EXPERIENCE & EDUCATION -->
        <main class="main-content">
          <div class="section-group">
            <h3>Work Experience</h3>
            <div v-for="exp in experiences" :key="exp.title" class="exp-box">
              <div class="exp-header">
                <h4>{{ exp.title }}</h4>
                <span class="date">{{ exp.year }}</span>
              </div>
              <p class="sub-title">{{ exp.company }}</p>
              <p class="desc">{{ exp.desc }}</p>
            </div>
            
            <!-- CTA DOWNLOAD OPSIONAL DI BAWAH PENGALAMAN -->
            <div class="footer-cta">
              <p>Interested in my full background?</p>
              <a :href="cvLink" download="CV SAHAT GOHI TUA.pdf" class="text-link">Get the full PDF Resume →</a>
            </div>
          </div>

          <div class="section-group">
            <h3>Education</h3>
            <div class="exp-box no-border">
              <div class="exp-header">
                <h4>Informatics Engineering - Degree</h4>
                <span class="date">2018 - 2022</span>
              </div>
              <p class="sub-title">Institut Teknologi PLN</p>
            </div>
          </div>
        </main>

        <!-- RIGHT: EXPERTISE & HOBBIES -->
        <aside class="sidebar">
          <div class="section-group">
            <h3>Expertise</h3>
            <p class="expertise-text">
              Specializing in <strong>Web Development</strong>, <strong>UI/UX Design</strong>, and <strong>Visual Branding</strong>.
            </p>
            <div class="tags">
              <span class="tag">Layout</span>
              <span class="tag">Typography</span>
              <span class="tag">Color Theory</span>
            </div>
          </div>

          <div class="section-group">
            <h3>Hobbies</h3>
            <div class="hobby-list">
              <span title="Gaming">🎮</span>
              <span title="Music">🎧</span>
              <span title="Photography">📷</span>
              <span title="Travel">✈️</span>
            </div>
          </div>
        </aside>

      </div>
    </div>
  </section>
</template>

<style scoped>
/* CSS TAMBAHAN UNTUK CTA */
.cta-wrapper {
  margin-top: 30px;
}

.cta-button {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: #38bdf8;
  color: #0a0a0c;
  padding: 12px 24px;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 700;
  text-decoration: none;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(56, 189, 248, 0.2);
}

.cta-button:hover {
  transform: translateY(-2px);
  background: #ffffff;
  box-shadow: 0 8px 25px rgba(56, 189, 248, 0.3);
}

.footer-cta {
  margin-top: 40px;
  padding: 20px;
  background: rgba(255,255,255,0.02);
  border-radius: 12px;
  text-align: center;
}

.footer-cta p {
  font-size: 13px;
  color: #64748b;
  margin-bottom: 8px;
}

.text-link {
  color: #38bdf8;
  text-decoration: none;
  font-size: 14px;
  font-weight: 600;
}

.text-link:hover {
  text-decoration: underline;
}

/* STYLE SEBELUMNYA TETAP SAMA */
.resume-wrapper {
  /* background: #0a0a0c; */
  color: #e2e8f0;
  min-height: 100vh;
  padding: 80px 20px;
  font-family: 'Inter', system-ui, sans-serif;
}

.container { max-width: 1100px; margin: 0 auto; }
.header { text-align: center; margin-bottom: 70px; }
.badge {
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 3px;
  color: #38bdf8;
  font-weight: 700;
  border: 1px solid rgba(56, 189, 248, 0.3);
  padding: 5px 12px;
  border-radius: 100px;
}
h1 { font-size: 2.5rem; font-weight: 800; margin-top: 15px; color: #ffffff; }
.header-line { width: 50px; height: 3px; background: #38bdf8; margin: 20px auto 0; }
.content-grid { display: grid; grid-template-columns: 250px 1fr 250px; gap: 50px; }
.section-group { margin-bottom: 40px; }
h3 { font-size: 12px; text-transform: uppercase; letter-spacing: 1.5px; color: #64748b; margin-bottom: 25px; font-weight: 700; }
.skill-item { margin-bottom: 18px; }
.skill-label { display: flex; justify-content: space-between; font-size: 13px; margin-bottom: 6px; color: #cbd5e1; }
.val { color: #38bdf8; font-weight: 600; }
.progress-bar { height: 4px; background: #1e293b; border-radius: 2px; }
.progress-fill { height: 100%; background: #38bdf8; border-radius: 2px; }
.exp-box { margin-bottom: 30px; padding-bottom: 20px; border-bottom: 1px solid rgba(255,255,255,0.05); }
.no-border { border: none; }
.exp-header { display: flex; justify-content: space-between; align-items: center; }
h4 { font-size: 18px; font-weight: 600; color: #ffffff; }
.date { font-size: 12px; color: #38bdf8; font-weight: 600; }
.sub-title { font-size: 14px; color: #94a3b8; margin-bottom: 8px; }
.desc { font-size: 14px; color: #64748b; line-height: 1.6; }
.lang-item { display: flex; align-items: center; font-size: 14px; margin-bottom: 10px; }
.dot-separator { flex-grow: 1; border-bottom: 1px dotted #334155; margin: 0 10px; }
.lang-level { color: #64748b; }
.expertise-text { font-size: 14px; line-height: 1.7; color: #94a3b8; margin-bottom: 15px; }
.tags { display: flex; flex-wrap: wrap; gap: 8px; }
.tag { font-size: 11px; background: #1e293b; color: #cbd5e1; padding: 4px 10px; border-radius: 4px; }
.hobby-list { display: flex; gap: 15px; font-size: 20px; }

@media (max-width: 1000px) {
  .content-grid { grid-template-columns: 1fr; gap: 20px; }
}
</style>