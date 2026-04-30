<script setup>
import { ref, computed } from 'vue'
// Pastikan path data json kamu sudah benar
import data from '../data/portfolio.json'

const activeCategory = ref('all')
const categories = ['all', 'website', 'machine learning', 'design']

const filteredData = computed(() => {
  // Pastikan data ada sebelum di-filter
  if (!data) return []
  if (activeCategory.value === 'all') return data
  return data.filter(item => item.category.toLowerCase() === activeCategory.value.toLowerCase())
})

// Fungsi untuk handle klik filter
const setCategory = (cat) => {
  activeCategory.value = cat
}
// Fungsi untuk memanggil gambar dari folder assets secara dinamis
const getImageUrl = (name) => {
  return new URL(`../assets/${name}`, import.meta.url).href
}
</script>

<template>
  <section class="portfolio">
    <div class="container">
      
      <header class="portfolio-header">
        <span class="badge">Works</span>
        <h1>Featured Projects</h1>
        <p class="subtitle">Selected works from web development to visual design.</p>
      </header>

      <!-- FILTER -->
      <div class="filter-group">
        <button
          v-for="cat in categories"
          :key="cat"
          :class="{ active: activeCategory === cat }"
          @click="setCategory(cat)"
        >
          {{ cat }}
        </button>
      </div>

      <!-- GRID -->
      <div class="portfolio-grid">
          <div v-for="item in filteredData" :key="item.id" class="project-card">
            <div class="image-wrapper">
              <!-- <img :src="item.image" :alt="item.title" /> -->
               <img :src="getImageUrl(item.image)" :alt="item.title" />
              
              <!-- Tambahkan v-if di sini -->
              <div v-if="item.link" class="overlay">
                <a :href="item.link" target="_blank" class="overlay-link">
                  <span class="view-detail">
                    Visit Project
                    <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="margin-left: 5px;"><line x1="7" y1="17" x2="17" y2="7"></line><polyline points="7 7 17 7 17 17"></polyline></svg>
                  </span>
                </a>
              </div>
              
              <!-- Opsional: Kalau link kosong, munculkan badge "Internal Project" atau "Coming Soon" -->
              <div v-else class="overlay no-link">
                <span class="status-badge">Private Project</span>
              </div>
          </div>

          <div class="project-info">
            <div class="meta">
              <span class="category-tag">{{ item.category }}</span>
            </div>
            <h3>{{ item.title }}</h3>
            <p>{{ item.description }}</p>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
.portfolio {
  /* background: #0a0a0c; */
  color: #ffffff;
  padding: 100px 20px;
  min-height: 100vh;
  font-family: 'Inter', sans-serif;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
}

/* HEADER */
.portfolio-header {
  text-align: center;
  margin-bottom: 60px;
}

.badge {
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 3px;
  color: #38bdf8;
  font-weight: 700;
  display: block;
  margin-bottom: 10px;
}

h1 {
  font-size: 2.5rem;
  font-weight: 800;
  margin-bottom: 15px;
}

.subtitle {
  color: #64748b;
  font-size: 16px;
}

/* FILTER */
.filter-group {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 50px;
}

.filter-group button {
  padding: 8px 24px;
  border: 1px solid #1e293b;
  background: transparent;
  color: #94a3b8;
  border-radius: 100px;
  cursor: pointer;
  font-size: 14px;
  text-transform: capitalize;
  transition: all 0.3s ease;
}

.filter-group button.active {
  background: #38bdf8;
  color: #0a0a0c;
  border-color: #38bdf8;
  font-weight: 600;
}

/* GRID */
.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 40px;
}

/* CARD */
.project-card {
  group: hover;
  transition: transform 0.4s ease;
}

.image-wrapper {
  position: relative;
  aspect-ratio: 16/10;
  overflow: hidden;
  border-radius: 12px;
  background: #1e293b;
  margin-bottom: 20px;
}

.image-wrapper img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s cubic-bezier(0.25, 1, 0.5, 1);
}

.project-card:hover img {
  transform: scale(1.05);
}

/* Update CSS untuk overlay agar link membungkus penuh */
.overlay {
  position: absolute;
  inset: 0;
  background: rgba(10, 10, 12, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
  backdrop-filter: blur(4px);
}

.overlay-link {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
  color: white;
}

.no-link {
  cursor: default; /* Biar user tau ini nggak bisa diklik */
}

.status-badge {
  font-size: 12px;
  color: #64748b;
  border: 1px solid #1e293b;
  padding: 6px 12px;
  border-radius: 100px;
  background: rgba(30, 41, 59, 0.4);
}

.project-card:hover .overlay {
  opacity: 1;
}

.view-detail {
  padding: 12px 24px;
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 100px;
  font-size: 13px;
  font-weight: 600;
  display: flex;
  align-items: center;
  background: rgba(255, 255, 255, 0.1);
  transition: 0.3s;
}
.view-detail:hover {
  background: #38bdf8;
  border-color: #38bdf8;
  color: #0a0a0c;
}

/* INFO */
.project-info h3 {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 8px;
  color: #f8fafc;
}

.project-info p {
  color: #64748b;
  font-size: 14px;
  line-height: 1.6;
}

.meta {
  margin-bottom: 10px;
}

.category-tag {
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #38bdf8;
  font-weight: 700;
}

/* RESPONSIVE */
@media (max-width: 768px) {
  .portfolio-grid {
    grid-template-columns: 1fr;
  }
  .portfolio {
    padding: 60px 20px;
  }
}
</style>