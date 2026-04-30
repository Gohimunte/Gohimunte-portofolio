<script setup>
import { ref, onMounted, computed } from 'vue'
import data from '../data/portfolio.json'

const show = ref(false)

onMounted(() => {
  setTimeout(() => {
    show.value = true
  }, 200)
})

const phone = "6287730222732" // Ganti dengan nomor asli lo
const waLink = `https://wa.me/${phone}?text=Halo saya tertarik dengan jasa Anda`
const topPortfolio = computed(() => data.slice(0, 3))

const getImageUrl = (name) => {
  return new URL(`../assets/${name}`, import.meta.url).href
}
</script>

<template>
  <!-- HERO SECTION -->
  <section class="hero">
    <div class="hero-bg"></div>
    <div class="container hero-container">
      <div class="hero-content" :class="{ 'show': show }">
        <span class="badge">Available for Projects</span>
        <h1 class="hero-name">Gohi Munte</h1>
        <h2 class="hero-role">
          Crafting Digital Experience through <span>Web & Design</span>
        </h2>
        <p class="hero-desc">
          Membantu bisnis dan personal brand tampil lebih profesional dengan website modern yang berperforma tinggi dan desain visual yang estetik.
        </p>
        <div class="hero-actions">
          <a :href="waLink" target="_blank" class="btn btn-primary">
            🚀 Konsultasi Gratis
          </a>
          <RouterLink to="/portfolio" class="btn btn-outline">
            Lihat Portofolio
          </RouterLink>
        </div>
      </div>
    </div>
  </section>

  <!-- WHY CHOOSE ME -->
  <section class="why-section">
    <div class="container">
      <div class="section-header center">
        <span class="label">Advantages</span>
        <h2>Kenapa Pilih Gue?</h2>
      </div>

      <div class="why-grid">
        <div class="why-card">
          <div class="why-icon">⚡</div>
          <h3>Fast & Responsive</h3>
          <p>Website ringan, akses secepat kilat, dan tampilan sempurna di semua jenis perangkat.</p>
        </div>

        <div class="why-card active">
          <div class="why-icon">🎯</div>
          <h3>Fokus ke Hasil</h3>
          <p>Bukan sekadar estetika, tapi membangun kredibilitas yang meningkatkan konversi bisnis lo.</p>
        </div>

        <div class="why-card">
          <div class="why-icon">🎨</div>
          <h3>Premium Design</h3>
          <p>Tampilan eksklusif dan modern yang dirancang khusus untuk merefleksikan identitas brand lo.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- PORTFOLIO PREVIEW -->
  <section class="preview-section">
    <div class="container">
      <div class="section-header flex-header">
        <div>
          <span class="label">Recent Works</span>
          <h2>Project Unggulan</h2>
        </div>
        <RouterLink to="/portfolio" class="text-link desktop-only">
          Lihat Semua Project →
        </RouterLink>
      </div>

      <!-- GRID -->
      <!-- Bagian Grid Portfolio di Template -->
<div class="portfolio-grid">
  <div v-for="item in topPortfolio" :key="item.id" class="project-card">
    <div class="card-img">
      <!-- UPDATE DI SINI: Gunakan getImageUrl -->
      <img :src="getImageUrl(item.image)" :alt="item.title" />
      
      <!-- Overlay hanya muncul jika ada link -->
      <div v-if="item.link" class="card-overlay">
        <a :href="item.link" target="_blank" class="card-btn">View Detail</a>
      </div>
      
      <div v-else class="card-overlay no-link">
        <span class="status-badge">Showcase Only</span>
      </div>
    </div>
    
    <div class="card-body">
      <span class="card-cat">{{ item.category }}</span>
      <h3>{{ item.title }}</h3>
      <p>{{ item.description }}</p>
    </div>
  </div>
</div>

      <div class="mobile-only center mt-40">
        <RouterLink to="/portfolio" class="btn btn-outline full-width">
          Lihat Semua Portofolio
        </RouterLink>
      </div>
    </div>
  </section>

  <!-- BOTTOM CTA -->
  <section class="bottom-cta">
    <div class="container">
      <div class="cta-box">
        <h2>Siap Memulai Project?</h2>
        <p>Yuk konsultasikan kebutuhan digital lo sekarang dan buat brand lo makin stand out.</p>
        <a :href="waLink" target="_blank" class="btn btn-primary btn-big">
          Chat via WhatsApp
        </a>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* UTILITIES */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
}

.center { text-align: center; }
.label { font-size: 11px; text-transform: uppercase; letter-spacing: 3px; color: #38bdf8; font-weight: 700; margin-bottom: 12px; display: block; }
.mt-40 { margin-top: 40px; }

/* HERO */
.hero {
  height: 100vh;
  min-height: 700px;
  display: flex;
  align-items: center;
  position: relative;
  background: #020617;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 80% 20%, rgba(56, 189, 248, 0.15) 0%, transparent 40%);
}

.hero-content {
  max-width: 700px;
  opacity: 0;
  transform: translateY(30px);
  transition: all 1s cubic-bezier(0.2, 0.8, 0.2, 1);
}

.hero-content.show {
  opacity: 1;
  transform: translateY(0);
}

.badge {
  background: rgba(56, 189, 248, 0.1);
  color: #38bdf8;
  padding: 6px 16px;
  border-radius: 100px;
  font-size: 12px;
  font-weight: 600;
  border: 1px solid rgba(56, 189, 248, 0.2);
}

.hero-name {
  font-size: 80px;
  font-weight: 900;
  margin: 20px 0 10px;
  letter-spacing: -3px;
  line-height: 0.9;
}

.hero-role {
  font-size: 24px;
  color: #94a3b8;
  font-weight: 400;
}

.hero-role span {
  color: #ffffff;
  font-weight: 700;
}

.hero-desc {
  margin: 25px 0 40px;
  color: #64748b;
  font-size: 18px;
  line-height: 1.6;
}

.hero-actions {
  display: flex;
  gap: 16px;
}

/* BUTTONS */
.btn {
  padding: 14px 28px;
  border-radius: 12px;
  font-weight: 700;
  text-decoration: none;
  transition: all 0.3s ease;
  font-size: 15px;
  display: inline-flex;
  align-items: center;
}

.btn-primary {
  background: #38bdf8;
  color: #020617;
}

.btn-primary:hover {
  background: #ffffff;
  transform: translateY(-3px);
  box-shadow: 0 10px 30px rgba(56, 189, 248, 0.3);
}

.btn-outline {
  border: 1px solid #1e293b;
  color: #ffffff;
}

.btn-outline:hover {
  background: #1e293b;
}

/* WHY SECTION */
.why-section {
  padding: 120px 0;
  background: #020617;
}

.why-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
  margin-top: 60px;
}

.why-card {
  padding: 40px;
  background: #0f172a;
  border-radius: 24px;
  border: 1px solid #1e293b;
  transition: all 0.3s ease;
}

.why-card.active {
  border-color: #38bdf8;
  background: radial-gradient(circle at top right, #1e293b, #0f172a);
}

.why-icon { font-size: 32px; margin-bottom: 20px; }
.why-card h3 { margin-bottom: 12px; font-size: 20px; }
.why-card p { color: #64748b; line-height: 1.6; }

/* PREVIEW PORTFOLIO */
.preview-section {
  padding: 120px 0;
  background: #020617;
}

.flex-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 60px;
}

.section-header h2 { font-size: 42px; letter-spacing: -1px; }

.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.project-card {
  background: transparent;
}

.card-img {
  position: relative;
  border-radius: 20px;
  overflow: hidden;
  aspect-ratio: 4/3;
  background: #1e293b;
}

.card-img img { width: 100%; height: 100%; object-fit: cover; transition: 0.5s; }

.card-overlay {
  position: absolute;
  inset: 0;
  background: rgba(2, 6, 23, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: 0.3s;
  backdrop-filter: blur(4px);
}

.project-card:hover .card-overlay { opacity: 1; }
.project-card:hover img { transform: scale(1.1); }

.no-link {
  background: rgba(2, 6, 23, 0.4) !important; /* Lebih transparan */
  cursor: default;
}

.status-badge {
  font-size: 11px;
  color: #94a3b8;
  border: 1px solid rgba(148, 163, 184, 0.3);
  padding: 5px 12px;
  border-radius: 100px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.card-btn {
  padding: 10px 20px;
  background: white;
  color: black;
  border-radius: 100px;
  font-weight: 700;
  text-decoration: none;
  font-size: 13px;
  transition: 0.3s;
}

.card-btn:hover {
  background: #38bdf8;
  transform: scale(1.05);
}

.card-body { padding: 20px 0; }
.card-cat { color: #38bdf8; font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: 1px; }
.card-body h3 { margin: 8px 0; font-size: 22px; }
.card-body p { color: #64748b; font-size: 14px; line-height: 1.5; }

.text-link {
  color: #38bdf8;
  text-decoration: none;
  font-weight: 700;
}

/* BOTTOM CTA */
.bottom-cta {
  padding: 100px 0 150px;
}

.cta-box {
  background: linear-gradient(to right, #0f172a, #1e293b);
  padding: 80px 40px;
  border-radius: 40px;
  text-align: center;
  border: 1px solid #1e293b;
}

.cta-box h2 { font-size: 48px; margin-bottom: 15px; letter-spacing: -2px; }
.cta-box p { color: #94a3b8; font-size: 18px; margin-bottom: 40px; }

/* RESPONSIVE */
@media (max-width: 1024px) {
  .hero-name { font-size: 60px; }
  .why-grid, .portfolio-grid { grid-template-columns: 1fr 1fr; }
}

@media (max-width: 768px) {
  .hero-name { font-size: 48px; }
  .why-grid, .portfolio-grid { grid-template-columns: 1fr; }
  .desktop-only { display: none; }
  .section-header h2 { font-size: 32px; }
  .cta-box h2 { font-size: 32px; }
  .hero-actions { flex-direction: column; }
  .btn { justify-content: center; }
}
</style>