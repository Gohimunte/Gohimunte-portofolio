<script setup>
const social = {
  wa: "https://wa.me/6287730222732",
  ig: "https://instagram.com/gohi_munte",
  fb: "https://facebook.com/gohimunte",
  email: "mailto:sahat1831101@gmail.com"
}
</script>

<template>
  <section class="about container">
    <!-- LEFT -->
    <div class="left">
      <span class="label">Personal Info</span>
      <h1>About Me</h1>

      <p class="desc">
        Saya adalah seorang Web Developer dan Visual Designer yang berfokus
        pada pembuatan website modern dan desain visual yang tidak hanya menarik,
        tetapi juga memiliki tujuan yang jelas.
      </p>

      <p class="desc">
        Saya membantu bisnis dan personal brand untuk tampil lebih profesional
        di dunia digital melalui tampilan yang clean, pengalaman pengguna yang nyaman,
        serta pendekatan desain yang berorientasi pada hasil.
      </p>

      <!-- LETS CONNECT -->
      <div class="connect">
        <h3>Let’s Connect</h3>
        <div class="icons">
          <!-- WhatsApp Icon -->
          <a :href="social.wa" target="_blank" aria-label="WhatsApp">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path></svg>
          </a>
          <!-- Instagram Icon -->
          <a :href="social.ig" target="_blank" aria-label="Instagram">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line></svg>
          </a>
          <!-- Facebook Icon -->
          <a :href="social.fb" target="_blank" aria-label="Facebook">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"></path></svg>
          </a>
          <!-- Email Icon -->
          <a :href="social.email" aria-label="Email">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path><polyline points="22,6 12,13 2,6"></polyline></svg>
          </a>
        </div>
      </div>
    </div>

    <!-- RIGHT -->
    <div class="right">
      <div class="image-frame">
        <img src="../assets/fotodiri.png" alt="Sahat Gohi Tua Munte" />
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 80px;
  align-items: center;
  padding: 120px 24px;
  /* background: #020617; */
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.label {
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 3px;
  color: #38bdf8;
  font-weight: 700;
  display: block;
  margin-bottom: 12px;
}

.left h1 {
  font-size: 48px;
  font-weight: 800;
  margin-bottom: 24px;
  letter-spacing: -1px;
}

.desc {
  color: #94a3b8;
  line-height: 1.8;
  margin-bottom: 20px;
  font-size: 16px;
}

/* CONNECT */
.connect {
  margin-top: 40px;
}

.connect h3 {
  font-size: 18px;
  margin-bottom: 16px;
  color: #f8fafc;
}

.icons {
  display: flex;
  gap: 15px;
}

.icons a {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 50px;
  height: 50px;
  background: #0f172a;
  border: 1px solid #1e293b;
  border-radius: 12px;
  color: #94a3b8;
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
}

.icons a:hover {
  transform: translateY(-5px);
  background: #38bdf8;
  color: #020617;
  border-color: #38bdf8;
  box-shadow: 0 10px 20px rgba(56, 189, 248, 0.2);
}

/* RIGHT IMAGE */
.right {
  display: flex;
  justify-content: center;
}

.image-frame {
  position: relative;
  z-index: 1;
}

.image-frame::after {
  content: '';
  position: absolute;
  inset: 10px -10px -10px 10px;
  border: 2px solid #38bdf8;
  border-radius: 24px;
  z-index: -1;
  transition: 0.3s;
}

.image-frame:hover::after {
  inset: 0;
}

.right img {
  width: 320px;
  height: 400px;
  border-radius: 24px;
  object-fit: cover;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
  background: #1e293b;
}

/* RESPONSIVE */
@media (max-width: 992px) {
  .about {
    gap: 40px;
  }
}

@media (max-width: 768px) {
  .about {
    grid-template-columns: 1fr;
    padding: 80px 24px;
    text-align: center;
  }

  .icons {
    justify-content: center;
  }

  .desc {
    margin-left: auto;
    margin-right: auto;
  }

  .right img {
    width: 280px;
    height: 350px;
    margin-top: 40px;
  }
}
</style>