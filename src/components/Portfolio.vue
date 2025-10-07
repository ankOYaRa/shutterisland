<template>
  <div>
    <h1>Portfolio</h1>
    <p>Are you looking for a professional surf photographer in Lembongan? Nice, you found us! SHUTTER ISLAND  surf photography and surf videography around Lembongan island, and Bali in Indonesia. Our surf photography services we have 2 options photo or video. 
Having pictures and videos of you surfing is not only very nice, but also a really good way to improve your surfing. You get to see what you are doing and what you need to improve. We use professional equipment by Nikon services for you.
If you wish to have photos or videos of your surf session in Lembongan we are ready to help you with that. Make memories while surfing in Lembongan and we will capture them for you to keep.</p>
    <div class="portfolio-marquee">
      <div class="marquee-row marquee-right">
        <div class="marquee-track">
          <img v-for="(img, i) in images" :key="'r1-'+i" :src="img" :alt="'Portfolio '+(i+1)" />
          <img v-for="(img, i) in images" :key="'r1b-'+i" :src="img" :alt="'Portfolio '+(i+1)" />
          <img v-for="(img, i) in images" :key="'r1c-'+i" :src="img" :alt="'Portfolio '+(i+1)" />
        </div>
      </div>
      <div class="marquee-row marquee-left">
        <div class="marquee-track">
          <img v-for="(img, i) in images2" :key="'r2-'+i" :src="img" :alt="'Portfolio '+(i+5)" />
          <img v-for="(img, i) in images2" :key="'r2b-'+i" :src="img" :alt="'Portfolio '+(i+5)" />
          <img v-for="(img, i) in images2" :key="'r2c-'+i" :src="img" :alt="'Portfolio '+(i+5)" />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import img1 from '../assets/IMG_8568.JPG'
import img2 from '../assets/IMG_8616.JPG'
import img3 from '../assets/IMG_8651.JPG'
import img4 from '../assets/IMG_8688.JPG'
import img5 from '../assets/IMG_8654.JPG'

import img6 from '../assets/IMG_8711.JPG'
import img7 from '../assets/IMG_8713.JPG'
import img8 from '../assets/IMG_8718.JPG'
import img9 from '../assets/IMG_8755.JPG'
import img10 from '../assets/IMG_8761.JPG'

const images = [img1, img2, img3, img4, img5]
const images2 = [img6, img7, img8, img9, img10]
</script>

<style scoped>
h1 {
  font-size: 2.5em;
  margin-bottom: 20px;
  text-align: center;
}
p {
  font-size: 0,7em;
  text-align: center;
  margin: 0 auto;
  line-height: 1.6;
  max-width: 95%;
}

.portfolio-marquee {
  margin: 2rem 0;
  display: flex;
  flex-direction: column;
  gap: 30px;
}
.marquee-row {
  overflow: hidden;
  width: 100%;
  height: 180px;
  position: relative;
  background: #f7f8fa;
  border-radius: 12px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.04);
  display: flex;
  align-items: center;
}
.marquee-track {
  display: flex;
  width: max-content;
  animation-timing-function: linear;
  animation-iteration-count: infinite;
  height: 100%;
}
.marquee-right .marquee-track {
  animation-name: marquee-right;
  animation-duration: 16s;
}
.marquee-left .marquee-track {
  animation-name: marquee-left;
  animation-duration: 16s;
}
.marquee-row img {
  width: 220px;
  height: 160px;
  object-fit: cover;
  margin: 10px 16px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.07);
  background: #eee;
  flex-shrink: 0;
  display: block;
}

@keyframes marquee-right {
  0% { transform: translateX(0); }
  100% { transform: translateX(-33.333%); }
}
@keyframes marquee-left {
  0% { transform: translateX(-33.333%); }
  100% { transform: translateX(0); }
}

@media (max-width: 900px) {
  .marquee-row img {
    width: 140px;
    height: 100px;
    margin: 8px 8px;
  }
  .marquee-row {
    height: 110px;
  }
}
@media (max-width: 600px) {
  .marquee-row img {
    width: 100px;
    height: 70px;
    margin: 6px 4px;
  }
  .marquee-row {
    height: 80px;
  }
}
</style>