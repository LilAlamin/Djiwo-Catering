<template>
  <section id="inquiry" class="section section-bg-dark">
    <div class="container">
      <div class="grid-2">
        <!-- Info Column -->
        <div class="inquiry-info fade-in">
          <span class="section-subtitle">Pemesanan Cepat</span>
          <h2 class="section-title">Kirim Pesanan Langsung via WhatsApp</h2>
          <p class="inquiry-lead">
            Isi detail pesanan katering pilihan Anda di bawah ini. Data pesanan Anda akan otomatis terangkum untuk dikirim langsung via WhatsApp ke Customer Service kami.
          </p>

          <div class="benefit-list">
            <div class="benefit-item">
              <span class="benefit-check">✓</span>
              <div>
                <h4>Pemesanan Mudah &amp; Tanpa Ribet</h4>
                <p>Kirim detail pesanan Anda langsung ke chat WhatsApp tanpa perlu registrasi akun atau login.</p>
              </div>
            </div>
            <div class="benefit-item">
              <span class="benefit-check">✓</span>
              <div>
                <h4>Konsultasi Lebih Personal</h4>
                <p>Tanya-tanya seputar menu, jumlah pemesanan, maupun harga bisa langsung didiskusikan via WhatsApp.</p>
              </div>
            </div>
            <div class="benefit-item">
              <span class="benefit-check">✓</span>
              <div>
                <h4>Respons Cepat &amp; Ramah</h4>
                <p>Customer Service kami akan segera merespons chat Anda untuk konfirmasi slot pengiriman dan pilihan menu kue.</p>
              </div>
            </div>
          </div>
        </div>

        <!-- Form Column -->
        <div class="inquiry-form-container glass-card-dark fade-in">
          <h3 class="form-header">Form Pemesanan Djiwo Catering</h3>
          
          <form @submit.prevent="submitToWhatsApp" class="inquiry-form">
            <!-- Name Input -->
            <div class="form-group">
              <label for="client-name">Nama Pemesan</label>
              <input 
                type="text" 
                id="client-name" 
                v-model="formData.name" 
                placeholder="Masukkan nama lengkap Anda..." 
                required 
                class="form-control"
              />
            </div>

            <!-- Delivery Date & Time -->
            <div class="form-group">
              <label for="delivery-datetime">Tanggal &amp; Waktu Pengiriman</label>
              <input 
                type="datetime-local" 
                id="delivery-datetime" 
                v-model="formData.deliveryDateTime" 
                required 
                class="form-control"
              />
            </div>

            <!-- Delivery Address -->
            <div class="form-group">
              <label for="delivery-address">Alamat Lengkap Pengiriman</label>
              <textarea 
                id="delivery-address" 
                v-model="formData.address" 
                placeholder="Tuliskan alamat lengkap pengantaran..." 
                required 
                class="form-control"
                rows="2"
              ></textarea>
            </div>

            <!-- Package Selection -->
            <div class="form-group">
              <label for="package-type">Pilih Paket Catering</label>
              <select id="package-type" v-model="formData.packageType" class="form-control">
                <option value="snack_box">Snack Box Premium (Rp 10.000 / box)</option>
                <option value="nasi_box">Nasi Box Premium (Rp 10.000 / box)</option>
                <option value="tumpeng">Nasi Tumpeng Premium (Rp 450.000 / paket)</option>
              </select>
            </div>

            <!-- Special Notes / Cake Request -->
            <div class="form-group">
              <label for="special-notes">Catatan Khusus / Pilihan Kue</label>
              <textarea 
                id="special-notes" 
                v-model="formData.notes" 
                placeholder="Contoh: Pilihan kue (risoles, pie buah, dadar gulung), request rasa tumpeng pedas/sedang, dll." 
                class="form-control"
                rows="2"
              ></textarea>
            </div>

            <!-- Submit Button -->
            <button type="submit" class="btn btn-accent form-submit-btn">
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" class="wa-icon"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path></svg>
              Kirim Pesanan via WhatsApp
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { reactive } from 'vue'

const formData = reactive({
  name: '',
  deliveryDateTime: '',
  address: '',
  packageType: 'snack_box',
  notes: ''
})

// Format Date Time to human readable Indonesian
const formatDateTime = (dateTimeStr) => {
  if (!dateTimeStr) return ''
  const dt = new Date(dateTimeStr)
  return new Intl.DateTimeFormat('id-ID', {
    dateStyle: 'long',
    timeStyle: 'short'
  }).format(dt) + ' WIB'
}

// Submit WhatsApp message compiler
const submitToWhatsApp = () => {
  const whatsappNumber = '6281326788510' // Customer Service Number
  
  let packageName = ''
  if (formData.packageType === 'snack_box') packageName = 'Snack Box Premium'
  else if (formData.packageType === 'nasi_box') packageName = 'Nasi Box Premium'
  else if (formData.packageType === 'tumpeng') packageName = 'Nasi Tumpeng Premium'

  const formattedDelivery = formatDateTime(formData.deliveryDateTime)

  const message = `Halo Djiwo Catering,

Saya ingin tanya-tanya atau melakukan pemesanan katering dengan rincian berikut:

*Nama:* ${formData.name}
*Waktu Pengiriman:* ${formattedDelivery}
*Alamat Pengiriman:* ${formData.address}
*Paket:* ${packageName}
*Catatan Khusus / Request Kue:* ${formData.notes || 'Tidak ada'}

Mohon info lebih lanjut. Terima kasih!`

  const waUrl = `https://api.whatsapp.com/send?phone=${whatsappNumber}&text=${encodeURIComponent(message)}`
  window.open(waUrl, '_blank')
}
</script>

<style scoped>
.inquiry-info {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.inquiry-lead {
  font-size: 1.1rem;
  line-height: 1.7;
  margin-bottom: 3rem;
}

.benefit-list {
  display: flex;
  flex-direction: column;
  gap: 1.75rem;
}

.benefit-item {
  display: flex;
  align-items: flex-start;
  gap: 1.25rem;
}

.benefit-check {
  width: 28px;
  height: 28px;
  background-color: rgba(52, 160, 164, 0.15);
  color: var(--accent-light);
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-sm);
  flex-shrink: 0;
  margin-top: 0.15rem;
}

.benefit-item h4 {
  font-family: var(--font-sans);
  color: var(--text-light);
  font-size: 1.1rem;
  margin-bottom: 0.25rem;
}

.benefit-item p {
  font-size: 0.9rem;
  opacity: 0.8;
}

/* Form Styles */
.inquiry-form-container {
  padding: 3rem;
  color: var(--text-light);
  z-index: 2;
}

.form-header {
  font-size: 1.6rem;
  color: var(--text-light);
  margin-bottom: 2rem;
  border-bottom: 1px solid var(--glass-border-dark);
  padding-bottom: 1rem;
}

.inquiry-form {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.form-group label {
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 0.02em;
}

.form-control {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid var(--glass-border-dark);
  border-radius: var(--radius-sm);
  padding: 0.85rem 1.25rem;
  font-size: 0.95rem;
  color: var(--text-light);
  font-family: var(--font-sans);
  outline: none;
  transition: all var(--transition-fast);
}

.form-control:focus {
  border-color: var(--accent-light);
  box-shadow: 0 0 10px rgba(52, 160, 164, 0.25);
  background: rgba(255, 255, 255, 0.12);
}

.form-control option {
  background-color: var(--bg-dark);
  color: var(--text-light);
}

.form-help {
  font-size: 0.75rem;
  opacity: 0.7;
}



.form-submit-btn {
  width: 100%;
  margin-top: 0.5rem;
}

.wa-icon {
  margin-right: 0.5rem;
}

@media (max-width: 768px) {
  .inquiry-info {
    margin-bottom: 3rem;
  }
  .inquiry-form-container {
    padding: 2rem 1.5rem;
  }
}
</style>
