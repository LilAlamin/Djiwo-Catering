<template>
  <section id="testimonials" class="section">
    <div class="container">
      <div class="section-header">
        <span class="section-subtitle">Apa Kata Klien Kami</span>
        <h2 class="section-title">Kisah Sukses dari Setiap Acara</h2>
        <p>Kepuasan klien dan senyuman para tamu undangan adalah motivasi terbesar kami untuk terus memberikan kualitas kuliner terbaik.</p>
      </div>

      <div class="grid-3">
        <!-- Testimonial 1: Snack Box -->
        <div class="testimonial-card fade-in">
          <div class="card-glow-bg"></div>
          <div class="rating-stars">
            <span v-for="i in 5" :key="i" class="star">★</span>
          </div>
          <p class="feedback-text">
            "Snack box dari Djiwo Catering bener-bener juara! Kuenya lembut, rasanya pas tidak terlalu manis, dan isian asin seperti risoles dan lempernya sangat premium. Kemasan box-nya elegan, sangat cocok untuk rapat koordinasi penting kami."
          </p>
          <div class="client-profile">
            <div class="client-avatar">SB</div>
            <div>
              <h4 class="client-name">Ibu Sabrina (Kementerian Ristek)</h4>
              <p class="client-meta">Pemesanan 200 Snack Box Premium</p>
            </div>
          </div>
        </div>

        <!-- Testimonial 2: Nasi Box -->
        <div class="testimonial-card fade-in">
          <div class="card-glow-bg"></div>
          <div class="rating-stars">
            <span v-for="i in 5" :key="i" class="star">★</span>
          </div>
          <p class="feedback-text">
            "Kami selalu memesan nasi box dan snack box dari Djiwo untuk setiap acara training bulanan kantor. Rasa masakannya lezat, porsinya pas, dan lauknya lengkap. Sangat praktis untuk makan siang staf."
          </p>
          <div class="client-profile">
            <div class="client-avatar">KG</div>
            <div>
              <h4 class="client-name">Kencana Group</h4>
              <p class="client-meta">Rapat Bulanan &amp; Nasi Box</p>
            </div>
          </div>
        </div>

        <!-- Testimonial 3: Tumpengan / Family -->
        <div class="testimonial-card fade-in">
          <div class="card-glow-bg"></div>
          <div class="rating-stars">
            <span v-for="i in 5" :key="i" class="star">★</span>
          </div>
          <p class="feedback-text">
            "Nasi tumpengnya sangat cantik, hiasan daunnya rapi sekali bagaikan karya seni. Rasa nasi kuningnya gurih meresap, ayam bumbu rujak dan sambal goreng kentangnya enak banget. Tamu-tamu arisan semua memuji kelezatannya."
          </p>
          <div class="client-profile">
            <div class="client-avatar">IR</div>
            <div>
              <h4 class="client-name">Ibu Rahmawati</h4>
              <p class="client-meta">Syukuran Arisan &amp; Tumpengan</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.testimonial-card {
  background: var(--bg-primary);
  border: 1px solid rgba(13, 30, 61, 0.05);
  border-radius: var(--radius-md);
  padding: 2.5rem;
  box-shadow: var(--shadow-md);
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
  transition: all var(--transition-normal);
  overflow: hidden;
  cursor: default;
}

.testimonial-card:hover {
  transform: translateY(-5px);
  box-shadow: var(--shadow-lg), 0 12px 24px rgba(30, 96, 145, 0.04);
  border-color: rgba(30, 96, 145, 0.12);
}

.card-glow-bg {
  position: absolute;
  top: -100px;
  right: -100px;
  width: 200px;
  height: 200px;
  background: radial-gradient(circle, rgba(52, 160, 164, 0.04) 0%, transparent 70%);
  pointer-events: none;
  z-index: 1;
}

.rating-stars {
  color: var(--secondary-color);
  font-size: 1.15rem;
  margin-bottom: 1.25rem;
  position: relative;
  z-index: 2;
}

.feedback-text {
  font-size: 0.975rem;
  color: var(--text-dark);
  line-height: 1.7;
  font-style: italic;
  margin-bottom: 2rem;
  position: relative;
  z-index: 2;
  flex-grow: 1;
}

.client-profile {
  display: flex;
  align-items: center;
  gap: 1rem;
  position: relative;
  z-index: 2;
  border-top: 1px solid rgba(13, 30, 61, 0.06);
  padding-top: 1.25rem;
}

.client-avatar {
  width: 48px;
  height: 48px;
  border-radius: var(--radius-full);
  background: linear-gradient(135deg, var(--accent-color), var(--primary-light));
  color: var(--text-light);
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.05rem;
  letter-spacing: 0.05em;
  box-shadow: var(--shadow-sm);
  flex-shrink: 0;
}

.client-name {
  font-family: var(--font-sans);
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--primary-color);
  margin-bottom: 0.15rem;
}

.client-meta {
  font-size: 0.775rem;
  color: var(--text-muted);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.02em;
}
</style>
