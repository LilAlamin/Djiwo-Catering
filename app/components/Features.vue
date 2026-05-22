<template>
  <section id="features" class="section section-bg-alt">
    <div class="container">
      <div class="grid-2">
        <!-- Left: Image Showcase or Visual Accent -->
        <div class="features-visual fade-in">
          <div class="visual-decor"></div>
          <div class="experience-card glass-card">
            <span class="experience-years">7+</span>
            <span class="experience-label">Tahun Pengalaman Kuliner</span>
          </div>
          <!-- Grid of mini stats -->
          <div class="stats-grid">
            <div class="stat-box">
              <span class="stat-num">15K+</span>
              <span class="stat-desc">Snack Box Terkirim</span>
            </div>
            <div class="stat-box">
              <span class="stat-num">1.2K+</span>
              <span class="stat-desc">Klien Korporat &amp; Syukuran</span>
            </div>
            <div class="stat-box">
              <span class="stat-num">100K+</span>
              <span class="stat-desc">Porsi Disajikan</span>
            </div>
            <div class="stat-box">
              <span class="stat-num">100%</span>
              <span class="stat-desc">Halal & Higienis</span>
            </div>
          </div>
        </div>

        <!-- Right: Why Choose Us Content -->
        <div class="features-content fade-in">
          <span class="section-subtitle">Mengapa Memilih Kami</span>
          <h2 class="section-title">Komitmen Menyajikan Kesempurnaan Cita Rasa</h2>
          <p class="features-intro">
            Di Djiwo Catering, makanan bukan sekadar hidangan, melainkan sebuah karya seni kuliner. Kami berkomitmen memberikan pengalaman bersantap terbaik dengan keunggulan utama:
          </p>

          <div class="feature-items">
            <!-- Feature Item 1 -->
            <div class="feature-item">
              <div class="feature-icon-wrapper">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feature-icon"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"></path></svg>
              </div>
              <div class="feature-text">
                <h3 class="feature-title">Cita Rasa Otentik & Premium</h3>
                <p>Menggunakan bahan segar dan rempah-rempah berkualitas premium yang diracik langsung oleh Chef profesional berpengalaman.</p>
              </div>
            </div>

            <!-- Feature Item 2 -->
            <div class="feature-item">
              <div class="feature-icon-wrapper">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feature-icon"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
              </div>
              <div class="feature-text">
                <h3 class="feature-title">Garansi Pengiriman Tepat Waktu</h3>
                <p>Armada pengiriman katering khusus kami memastikan makanan sampai ke lokasi acara dengan aman, segar, hangat, dan tepat waktu.</p>
              </div>
            </div>

            <!-- Feature Item 3 -->
            <div class="feature-item">
              <div class="feature-icon-wrapper">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feature-icon"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"></path><polyline points="22 4 12 14.01 9 11.01"></polyline></svg>
              </div>
              <div class="feature-text">
                <h3 class="feature-title">Higienitas Standar Tinggi</h3>
                <p>Proses pengolahan makanan mengikuti protokol sanitasi ketat di dapur modern kami demi menjamin kebersihan dan kehalalan setiap menu.</p>
              </div>
            </div>

            <!-- Feature Item 4 -->
            <div class="feature-item">
              <div class="feature-icon-wrapper">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feature-icon"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v-2"></path><circle cx="9" cy="7" r="4"></circle><path d="M23 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
              </div>
              <div class="feature-text">
                <h3 class="feature-title">Pelayanan Ramah & Profesional</h3>
                <p>Pramusaji kami yang sopan dan sigap siap mendampingi acara Anda, melayani seluruh tamu undangan dengan standard perhotelan.</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.features-visual {
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 2rem 0;
}

.visual-decor {
  position: absolute;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle, rgba(30, 96, 145, 0.05) 0%, transparent 70%);
  z-index: 1;
}

.experience-card {
  background: linear-gradient(135deg, var(--primary-color), var(--primary-light));
  color: var(--text-light);
  padding: 2.5rem;
  border-radius: var(--radius-lg);
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  width: 85%;
  margin-bottom: 2rem;
  box-shadow: var(--shadow-lg);
  z-index: 2;
  border: 1px solid rgba(255, 255, 255, 0.1);
  position: relative;
  overflow: hidden;
}

.experience-card::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(212, 175, 55, 0.15) 0%, transparent 60%);
  pointer-events: none;
}

.experience-years {
  font-family: var(--font-serif);
  font-size: 5rem;
  font-weight: 800;
  line-height: 1;
  color: var(--secondary-color);
  margin-bottom: 0.5rem;
  text-shadow: 0 0 20px rgba(212, 175, 55, 0.3);
}

.experience-label {
  font-size: 1.1rem;
  font-weight: 600;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.25rem;
  width: 85%;
  z-index: 2;
}

.stat-box {
  background: var(--bg-primary);
  border: 1px solid rgba(13, 30, 61, 0.05);
  border-radius: var(--radius-md);
  padding: 1.5rem;
  text-align: center;
  box-shadow: var(--shadow-sm);
  transition: all var(--transition-fast);
}

.stat-box:hover {
  transform: translateY(-4px);
  border-color: rgba(30, 96, 145, 0.15);
  box-shadow: var(--shadow-md);
}

.stat-num {
  font-size: 1.75rem;
  font-weight: 800;
  color: var(--accent-color);
  display: block;
  margin-bottom: 0.25rem;
}

.stat-desc {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.features-content {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.features-intro {
  font-size: 1.05rem;
  color: var(--text-muted);
  margin-bottom: 2.5rem;
  line-height: 1.7;
}

.feature-items {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.feature-item {
  display: flex;
  align-items: flex-start;
  gap: 1.25rem;
}

.feature-icon-wrapper {
  width: 50px;
  height: 50px;
  background-color: var(--bg-primary);
  color: var(--accent-color);
  border: 1px solid rgba(30, 96, 145, 0.1);
  border-radius: var(--radius-md);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  box-shadow: var(--shadow-sm);
  transition: all var(--transition-fast);
}

.feature-item:hover .feature-icon-wrapper {
  background-color: var(--accent-color);
  color: var(--bg-primary);
  box-shadow: var(--shadow-glow);
  transform: scale(1.05);
}

.feature-icon {
  width: 24px;
  height: 24px;
}

.feature-text {
  flex-grow: 1;
}

.feature-title {
  font-family: var(--font-sans);
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--primary-color);
  margin-bottom: 0.35rem;
}

.feature-text p {
  font-size: 0.95rem;
  line-height: 1.6;
}

@media (max-width: 768px) {
  .experience-card {
    width: 100%;
  }
  .stats-grid {
    width: 100%;
  }
  .features-visual {
    margin-bottom: 3rem;
  }
}
</style>
