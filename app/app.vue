<template>
  <div class="app-layout">
    <!-- Nuxt Route Announcer for A11y accessibility -->
    <NuxtRouteAnnouncer />

    <!-- Premium Header Navigation -->
    <Header />

    <!-- Main Content Area -->
    <main>
      <!-- Hero Section -->
      <Hero />

      <!-- Services List Section -->
      <Services />

      <!-- Unique Value Propositions (Why Us) Section -->
      <Features />

      <!-- Testimonials / Customer Stories Section -->
      <Testimonials />

      <!-- Cost Calculator & Booking Inquiry Form Section -->
      <InquiryForm />
    </main>

    <!-- Footer Area -->
    <Footer />
  </div>
</template>

<style>
/* Global styles wrapper */
.app-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

main {
  flex-grow: 1;
}

/* Page transitions / Section animation entries */
.section {
  position: relative;
}
</style>
