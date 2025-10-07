<template>
  <div>
    <section id="home">
      <HeroSection />
    </section>
    <section id="portfolio">
      <Portfolio />
    </section>
    <section id="services">
      <PriceList />
    </section>
    <section id="contact">
      <Contact />
    </section>
  </div>
</template>

<script setup>
import HeroSection from '../components/HeroSection.vue'
import Contact from '../components/Contact.vue'
import Portfolio from '../components/Portfolio.vue'
import PriceList from '../components/PriceList.vue'

</script>

<style scoped>
html {
  scroll-behavior: smooth;
}

.home {
  text-align: center;
  padding: 2rem;
}

.btn {
  display: inline-block;
  margin: 1rem;
  padding: 0.5rem 1rem;
  background-color: #162F86;
  color: white;
  text-decoration: none;
  border-radius: 5px;
}

.btn:hover {
  background-color: #0f1f5b;
}
</style>