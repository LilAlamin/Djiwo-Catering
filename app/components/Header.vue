<template>
  <header class="main-header" :class="{ 'is-scrolled': isScrolled }">
    <div class="container nav-container">
      <a href="#" class="logo">
        <span class="logo-accent">D</span>jiwo <span class="logo-subtitle">Catering</span>
      </a>

      <!-- Desktop Navigation -->
      <nav class="nav-desktop">
        <a href="#" class="nav-link">Beranda</a>
        <a href="#services" class="nav-link">Layanan</a>
        <a href="#features" class="nav-link">Keunggulan</a>
        <a href="#testimonials" class="nav-link">Testimoni</a>
        <a href="#inquiry" class="nav-link">Pemesanan</a>
        <a href="#inquiry" class="btn btn-primary nav-cta">Pesan Sekarang</a>
      </nav>

      <!-- Mobile Menu Trigger -->
      <button class="mobile-menu-btn" @click="toggleMobileMenu" :class="{ 'is-active': isMobileMenuOpen }" aria-label="Toggle Menu">
        <span></span>
        <span></span>
        <span></span>
      </button>

      <!-- Mobile Navigation -->
      <Transition name="slide">
        <div v-if="isMobileMenuOpen" class="nav-mobile-overlay" @click.self="closeMobileMenu">
          <nav class="nav-mobile">
            <a href="#" class="nav-mobile-link" @click="closeMobileMenu">Beranda</a>
            <a href="#services" class="nav-mobile-link" @click="closeMobileMenu">Layanan</a>
            <a href="#features" class="nav-mobile-link" @click="closeMobileMenu">Keunggulan</a>
            <a href="#testimonials" class="nav-mobile-link" @click="closeMobileMenu">Testimoni</a>
            <a href="#inquiry" class="nav-mobile-link" @click="closeMobileMenu">Pemesanan</a>
            <a href="#inquiry" class="btn btn-primary nav-mobile-cta" @click="closeMobileMenu">Pesan Sekarang</a>
          </nav>
        </div>
      </Transition>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
  handleScroll()
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.main-header {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  padding: 1.5rem 0;
  transition: all var(--transition-normal);
}

.main-header.is-scrolled {
  padding: 1rem 0;
  background: var(--glass-bg);
  backdrop-filter: blur(20px) saturate(120%);
  -webkit-backdrop-filter: blur(20px) saturate(120%);
  border-bottom: 1px solid var(--glass-border);
  box-shadow: var(--shadow-sm);
}

.nav-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-family: var(--font-serif);
  font-size: 1.75rem;
  font-weight: 800;
  color: var(--primary-color);
  letter-spacing: -0.02em;
  display: flex;
  align-items: center;
  gap: 0.25rem;
}

.logo-accent {
  color: var(--accent-color);
  background: linear-gradient(135deg, var(--accent-color), var(--accent-light));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.logo-subtitle {
  font-family: var(--font-sans);
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: var(--secondary-color);
  margin-left: 0.25rem;
  align-self: flex-end;
  margin-bottom: 0.35rem;
}

.nav-desktop {
  display: flex;
  align-items: center;
  gap: 2.25rem;
}

.nav-link {
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--primary-light);
  position: relative;
  transition: color var(--transition-fast);
}

.nav-link:hover {
  color: var(--accent-color);
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -4px;
  left: 0;
  width: 0;
  height: 2px;
  background-color: var(--accent-color);
  transition: width var(--transition-fast);
}

.nav-link:hover::after {
  width: 100%;
}

.nav-cta {
  padding: 0.6rem 1.5rem;
  font-size: 0.9rem;
}

/* Mobile Menu Button */
.mobile-menu-btn {
  display: none;
  flex-direction: column;
  justify-content: space-between;
  width: 24px;
  height: 18px;
  background: transparent;
  border: none;
  cursor: pointer;
  z-index: 1001;
}

.mobile-menu-btn span {
  display: block;
  width: 100%;
  height: 2px;
  background-color: var(--primary-color);
  border-radius: 2px;
  transition: all var(--transition-fast);
}

.mobile-menu-btn.is-active span:nth-child(1) {
  transform: translateY(8px) rotate(45deg);
}

.mobile-menu-btn.is-active span:nth-child(2) {
  opacity: 0;
}

.mobile-menu-btn.is-active span:nth-child(3) {
  transform: translateY(-8px) rotate(-45deg);
}

/* Mobile Navigation Overlay */
.nav-mobile-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100vh;
  background: rgba(7, 17, 38, 0.4);
  backdrop-filter: blur(8px);
  z-index: 999;
}

.nav-mobile {
  position: absolute;
  top: 0;
  right: 0;
  width: 280px;
  height: 100%;
  background: var(--bg-primary);
  padding: 6rem 2rem 2rem;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  box-shadow: var(--shadow-lg);
  border-left: 1px solid rgba(0, 0, 0, 0.05);
}

.nav-mobile-link {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--primary-color);
  padding: 0.5rem 0;
  border-bottom: 1px solid var(--bg-secondary);
}

.nav-mobile-link:hover {
  color: var(--accent-color);
}

.nav-mobile-cta {
  margin-top: 1rem;
  width: 100%;
}

/* Transitions */
.slide-enter-active,
.slide-leave-active {
  transition: opacity var(--transition-fast);
}

.slide-enter-active .nav-mobile,
.slide-leave-active .nav-mobile {
  transition: transform var(--transition-normal);
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
}

.slide-enter-from .nav-mobile {
  transform: translateX(100%);
}

.slide-leave-to .nav-mobile {
  transform: translateX(100%);
}

@media (max-width: 768px) {
  .nav-desktop {
    display: none;
  }
  .mobile-menu-btn {
    display: flex;
  }
}
</style>
