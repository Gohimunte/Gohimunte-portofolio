<script setup>
import { RouterView, RouterLink } from 'vue-router'
</script>

<template>
  <div>
    <nav class="nav">
      <h2 class="logo">My Portofolio</h2>

      <div class="menu">
        <RouterLink to="/" active-class="active">Home</RouterLink>
        <RouterLink to="/about" active-class="active">About</RouterLink>
        <RouterLink to="/resume" active-class="active">Resume</RouterLink>
        <RouterLink to="/portfolio" active-class="active">Portfolio</RouterLink>
      </div>
    </nav>

    <RouterView />
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: 'Inter', sans-serif;
  background: #0f172a;
  color: white;
}

/* NAVBAR */
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 18px 60px;

  position: sticky;
  top: 0;
  z-index: 100;

  background: rgba(15, 23, 42, 0.6);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid rgba(255,255,255,0.05);
}

/* LOGO */
.logo {
  font-weight: bold;
  font-size: 20px;
  letter-spacing: 1px;

  background: linear-gradient(to right, #38bdf8, #6366f1);
  -webkit-background-clip: text;
  color: transparent;
}

/* MENU */
.menu {
  display: flex;
  gap: 25px;
}

.menu a {
  position: relative;
  text-decoration: none;
  color: #94a3b8;
  font-size: 14px;
  transition: 0.3s;
}

/* HOVER EFFECT */
.menu a:hover {
  color: white;
}

/* UNDERLINE ANIMATION */
.menu a::after {
  content: '';
  position: absolute;
  left: 0;
  bottom: -5px;
  width: 0%;
  height: 2px;
  background: linear-gradient(to right, #38bdf8, #6366f1);
  transition: width 0.3s ease;
}

.menu a:hover::after {
  width: 100%;
}

/* ACTIVE LINK */
.menu a.active {
  color: white;
}

.menu a.active::after {
  width: 100%;
}

/* EXTRA HOVER GLOW */
.menu a:hover {
  text-shadow: 0 0 8px rgba(56,189,248,0.6);
}

/* RESPONSIVE */
@media (max-width: 768px) {
  .nav {
    padding: 15px 20px;
  }

  .menu {
    gap: 15px;
    font-size: 12px;
  }
}
</style>