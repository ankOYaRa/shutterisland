<template>
  <section class="hero">
    <div class="overlay"></div>
    <div class="hero-content">
      <h1>MEMORIES YOUR JOURNEY</h1>
      <p class="subtitle">Capture your best moments with us</p>
    </div>
    <img class="hero-img" :src="cameraImg" alt="Photographer" />
  </section>
</template>

<script setup>
import cameraImg from '../assets/camera.jpg'
</script>

<style scoped>
.hero {
  position: relative;
  width: 100%;
  min-height: 380px;
  background: #ffb03ae7 url('../assets/backgroundHero.jpg') center/cover no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1rem 0 1rem;
  overflow: hidden;
}
.overlay {
  position: absolute;
  inset: 0;
  background: #ebb16bb3;
  z-index: 1;
}
.hero-content {
  position: relative;
  z-index: 2;
  text-align: center;
  max-width: 500px;
  padding: 0;
  margin: 0 auto;
}
.hero-content h1 {
  font-size: 2.2rem;
  font-weight: 700;
  color: #000000;
  margin-bottom: 1rem;
  text-align: left;
}
.subtitle {
  font-size: 1.1rem;
  color: #000000;
  margin-bottom: 1rem;
  font-style: italic;
  text-align: center;
}
.hero-img {
  position: relative;
  z-index: 2;
  max-width: 320px;
  width: 80vw;
  margin: 2rem auto 0 auto;
  border-radius: 18px;
  box-shadow: 0 8px 32px rgba(60,40,90,0.08);
  object-fit: cover;
  display: block;
}
@media (max-width: 900px) {
  .hero {
    flex-direction: column;
    min-height: 320px;
    padding: 2rem 1rem;
    margin-bottom: 1.5rem;
  }
  .hero-content {
    max-width: 100%;
  }
  .hero-img {
    width: 80vw;
    max-width: 260px;
    margin-bottom: 1.5rem;  
  }
}
@media (max-width: 700px) {
  .hero {
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    padding: 2rem 0.5rem 0 0.5rem;
  }
  .hero-content {
    width: 100%;
    max-width: 100%;
    text-align: left;
    margin: 0;              
    padding-left: 1.2rem;
    padding-right: 0;
  }
  .hero-content h1,
  .subtitle {
    text-align: left;
    margin-left: 0;
    margin-right: 0;
    padding-left: 0;
  }
  .hero-img {
    margin: 0 auto 1.2rem auto; 
    display: block;
  }
}
</style>