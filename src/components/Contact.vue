<template>
  <div class="contact">
    <h1>Contact Us</h1>
    <p>If you have any questions or would like to inquire about our photography services, please contact us form below:</p>
    <div class="social-links">
      <a href="https://instagram.com/shutterisland_jw" target="_blank" rel="noopener noreferrer" aria-label="Instagram">
        <img :src="instagramLogo" alt="Instagram" />
      </a>
      <a href="https://wa.me/6281339936035" target="_blank" rel="noopener noreferrer" aria-label="WhatsApp">
        <img :src="whatsappLogo" alt="WhatsApp" />
      </a>
      <a href="https://www.youtube.com/@Jukutsurf" target="_blank" rel="noopener noreferrer" aria-label="YouTube">
        <img :src="youtubeLogo" alt="YouTube" />
      </a>
    </div>
  </div>
</template>

<script setup>
import instagramLogo from '../assets/instagram.jpg'
import whatsappLogo from '../assets/whatsapp.jpg'
import youtubeLogo from '../assets/youtube.jpg'
</script>

<style scoped>
.contact {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  text-align: center;
}

h1 {
  font-size: 2.5em;
  margin-bottom: 20px;
}

p {
  font-size: 1.2em;
  margin-bottom: 30px;
}

.social-links {
  display: flex;
  justify-content: space-between;
  gap: 24px;
  margin-top: 16px;
}

.social-links img {
  width: 100px;
  height: 100px;
  object-fit: contain;
  transition: transform 0.2s;
  cursor: pointer;
}

@media (max-width: 768px) {
  .social-links img {
    width: 80px;
    height: 80px;
  }
}

@media (max-width: 600px) {
  .social-links img {
    width: 70px;
    height: 70px;
  }
}

.social-links a:hover img {
  transform: scale(1.15);
}
</style>