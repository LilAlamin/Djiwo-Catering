<template>
  <section class="hero-section">
    <!-- Ambient light glow behind -->
    <div class="glow-bg"></div>

    <div class="container hero-container">
      <div class="grid-2">
        <!-- Hero Text -->
        <div class="hero-content fade-in">
          <span class="section-subtitle animate-pulse">Spesialis Snack Box &amp; Nasi Tumpeng Premium</span>
          <h1 class="hero-title">
            Sajian Snack &amp; Nasi Tumpeng Lezat Untuk <span class="highlight-text">Momen Berharga</span> Anda
          </h1>
          <p class="hero-desc">
            Djiwo Catering menghadirkan kelezatan snack box premium, jajanan pasar estetik, dan nasi tumpeng tradisional bercita rasa bintang lima untuk acara kantor, syukuran, arisan, hingga gathering keluarga.
          </p>
          <div class="hero-actions">
            <a href="#services" class="btn btn-primary">
              Lihat Paket Menu
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="btn-icon"><line x1="5" y1="12" x2="19" y2="12"></line><polyline points="12 5 19 12 12 19"></polyline></svg>
            </a>
            <a href="#inquiry" class="btn btn-secondary">Hubungi Kami</a>
          </div>

          <!-- Trust Badges -->
          <div class="hero-badges">
            <div class="badge-item">
              <div class="badge-icon">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"></circle><path d="m9 12 2 2 4-4"></path></svg>
              </div>
              <span>100% Halal & Higienis</span>
            </div>
            <!-- <div class="badge-item">
              <div class="badge-icon">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M6 18H4a2 2 0 0 1-2-2v-5a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v5a2 2 0 0 1-2 2h-2"></path><path d="M6 9V3a1 1 0 0 1 1-1h10a1 1 0 0 1 1 1v6"></path><rect x="6" y="14" width="12" height="8" rx="1"></rect></svg>
              </div>
              <span>Chef Bersertifikat</span>
            </div> -->
          </div>
        </div>

        <!-- Hero Image Showcase -->
        <div class="hero-image-wrapper fade-in">
          <div class="image-border-decor animate-float"></div>
          <div class="main-image-container">
            <img src="/images/hero_catering.png" alt="Sajian Premium Djiwo Catering" class="hero-image" />
          </div>
          <!-- Floating Info Cards -->
          <div class="floating-info-card glass-card animate-float delay-1">
            <div class="star-rating">
              <span v-for="i in 5" :key="i" class="star">★</span>
            </div>
            <p class="rating-text">4.9/5 Rating Kepuasan</p>
            <p class="rating-sub">Dari 1,200+ Acara Klien</p>
          </div>
          
          <div class="floating-info-card-2 glass-card animate-float delay-2">
            <span class="info-icon">🍲</span>
            <div>
              <p class="info-title">Pilihan Menu Kue &amp; Snack</p>
              <p class="info-desc">150+ Pilihan Kue Tradisional &amp; Modern</p>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Scroll Down Icon -->
    <a href="#services" class="scroll-down" aria-label="Scroll Down">
      <span></span>
    </a>
  </section>
</template>

<style scoped>
.hero-section {
  padding-top: 10rem;
  padding-bottom: 7rem;
  background-color: var(--bg-secondary);
  overflow: hidden;
  position: relative;
}

.glow-bg {
  position: absolute;
  top: -20%;
  right: -10%;
  width: 50%;
  height: 80%;
  background: radial-gradient(circle, rgba(52, 160, 164, 0.12) 0%, rgba(255,255,255,0) 70%);
  z-index: 1;
  pointer-events: none;
}

.hero-container {
  position: relative;
  z-index: 2;
}

.hero-content {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.hero-title {
  font-size: 3.5rem;
  color: var(--primary-color);
  margin-bottom: 1.5rem;
  font-weight: 800;
  line-height: 1.15;
}

.highlight-text {
  background: linear-gradient(120deg, var(--accent-color), var(--accent-light));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  position: relative;
}

.hero-desc {
  font-size: 1.125rem;
  color: var(--text-muted);
  margin-bottom: 2.5rem;
  line-height: 1.7;
  max-width: 550px;
}

.hero-actions {
  display: flex;
  gap: 1rem;
  margin-bottom: 3rem;
}

.btn-icon {
  transition: transform var(--transition-fast);
}

.btn:hover .btn-icon {
  transform: translateX(4px);
}

.hero-badges {
  display: flex;
  gap: 2rem;
  border-top: 1px solid rgba(13, 30, 61, 0.08);
  padding-top: 2rem;
}

.badge-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.9rem;
  font-weight: 600;
  color: var(--primary-light);
}

.badge-icon {
  width: 36px;
  height: 36px;
  background-color: rgba(30, 96, 145, 0.08);
  color: var(--accent-color);
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Image Showcase styling */
.hero-image-wrapper {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
}

.image-border-decor {
  position: absolute;
  width: 90%;
  height: 90%;
  border: 3px solid var(--accent-light);
  opacity: 0.25;
  border-radius: var(--radius-lg);
  top: 10%;
  left: 10%;
  z-index: 1;
}

.main-image-container {
  position: relative;
  z-index: 2;
  border-radius: var(--radius-lg);
  overflow: hidden;
  box-shadow: var(--shadow-lg);
  border: 4px solid var(--bg-primary);
  aspect-ratio: 1;
}

.hero-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform var(--transition-slow);
}

.hero-image-wrapper:hover .hero-image {
  transform: scale(1.05);
}

/* Floating Info Cards */
.floating-info-card {
  position: absolute;
  bottom: 5%;
  left: -8%;
  padding: 1.25rem;
  z-index: 3;
  width: 220px;
}

.star-rating {
  color: var(--secondary-color);
  font-size: 1.1rem;
  margin-bottom: 0.25rem;
}

.rating-text {
  font-weight: 700;
  color: var(--primary-color);
  font-size: 0.95rem;
}

.rating-sub {
  font-size: 0.75rem;
  color: var(--text-muted);
}

.floating-info-card-2 {
  position: absolute;
  top: 15%;
  right: -5%;
  padding: 1rem;
  z-index: 3;
  width: 240px;
  display: flex;
  align-items: center;
  gap: 0.85rem;
}

.info-icon {
  font-size: 1.75rem;
  background-color: var(--bg-secondary);
  border-radius: var(--radius-sm);
  width: 42px;
  height: 42px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.info-title {
  font-weight: 700;
  color: var(--primary-color);
  font-size: 0.9rem;
  line-height: 1.2;
}

.info-desc {
  font-size: 0.75rem;
  color: var(--text-muted);
}

/* Scroll indicator */
.scroll-down {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  width: 24px;
  height: 40px;
  border: 2px solid var(--text-muted);
  border-radius: 12px;
  z-index: 2;
  cursor: pointer;
  opacity: 0.7;
  transition: opacity var(--transition-fast);
}

.scroll-down:hover {
  opacity: 1;
}

.scroll-down span {
  position: absolute;
  top: 8px;
  left: 50%;
  width: 6px;
  height: 6px;
  margin-left: -3px;
  background-color: var(--primary-color);
  border-radius: 50%;
  animation: scrollDownAnim 2s infinite;
}

@keyframes scrollDownAnim {
  0% { transform: translateY(0); opacity: 0; }
  50% { transform: translateY(12px); opacity: 1; }
  100% { transform: translateY(20px); opacity: 0; }
}

@media (max-width: 1200px) {
  .floating-info-card {
    left: -2%;
  }
  .floating-info-card-2 {
    right: -2%;
  }
}

@media (max-width: 1024px) {
  .hero-title {
    font-size: 2.75rem;
  }
}

@media (max-width: 768px) {
  .hero-section {
    padding-top: 8rem;
    padding-bottom: 5rem;
  }
  .hero-title {
    font-size: 2.25rem;
  }
  .hero-desc {
    margin-bottom: 2rem;
  }
  .hero-actions {
    flex-direction: column;
    width: 100%;
  }
  .hero-actions .btn {
    width: 100%;
  }
  .hero-badges {
    flex-direction: column;
    gap: 1rem;
  }
  .hero-image-wrapper {
    margin-top: 2rem;
  }
  .floating-info-card,
  .floating-info-card-2 {
    position: static;
    width: 100%;
    margin-top: 1rem;
    box-shadow: var(--shadow-sm);
  }
  .image-border-decor {
    display: none;
  }
}
</style>
