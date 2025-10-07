<template>
  <nav class="navbar">
    <div class="logo">
      <img src="../assets/logoSI.jpg" alt="Logo" />
      <span>Shutter Island</span>
    </div>
    <button class="menu-btn" @click="toggleMenu" aria-label="Toggle navigation">
      <span :class="{ open: menuOpen }"></span>
      <span :class="{ open: menuOpen }"></span>
      <span :class="{ open: menuOpen }"></span>
    </button>
    <div class="nav-links" :class="{ open: menuOpen }">
      <a @click="scrollToSection('home')" class="nav-link">Home</a>
      <a @click="scrollToSection('portfolio')" class="nav-link">Portfolio</a>
      <a @click="scrollToSection('services')" class="nav-link">Price List</a>
      <a @click="scrollToSection('contact')" class="nav-link">Contact</a>
    </div>
  </nav>
</template>

<script setup>
import { ref } from 'vue'
const menuOpen = ref(false)
const toggleMenu = () => (menuOpen.value = !menuOpen.value)
const closeMenu = () => (menuOpen.value = false)

const scrollToSection = (sectionId) => {
  closeMenu()
  const element = document.getElementById(sectionId)
  if (element) {
    // Optional: Add a small delay before scrolling for menu close animation
    setTimeout(() => {
      element.scrollIntoView({ behavior: 'smooth', block: 'start' })
    }, 100)
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@700&display=swap');

.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: linear-gradient(90deg, #3857ca 60%, #3A7CA5 100%);
  padding: 14px 32px;
  box-shadow: 0 4px 16px rgba(22, 47, 134, 0.15);
  font-family: 'Montserrat', sans-serif;
  position: relative;
  flex-wrap: nowrap;
  flex-direction: row;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo img {
  height: 36px;
  width: 36px;
  border-radius: 50%;
  background: #fff;
  object-fit: cover;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}

.logo span {
  color: #fff;
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: 2px;
}

.menu-btn {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  z-index: 10;
}
.menu-btn span {
  display: block;
  width: 28px;
  height: 3px;
  background: #fff;
  border-radius: 2px;
  transition: all 0.3s;
}
.menu-btn span.open:nth-child(1) {
  transform: translateY(8px) rotate(45deg);
}
.menu-btn span.open:nth-child(2) {
  opacity: 0;
}
.menu-btn span.open:nth-child(3) {
  transform: translateY(-8px) rotate(-45deg);
}

.nav-links {
  display: flex;
  gap: 28px;
  align-items: center;
  transition: all 0.3s;
}
.nav-link {
  color: #fff;
  text-decoration: none;
  font-size: 1.1rem;
  position: relative;
  transition: color 0.2s;
  padding: 4px 0;
}
.nav-link::after {
  content: '';
  display: block;
  width: 0;
  height: 3px;
  background: #6b5b46;
  transition: width 0.3s, left 0.3s;
  position: absolute;
  left: 50%;
  bottom: -2px;
  transform: translateX(-50%);
}
.nav-link:hover {
  color: #f7b867;
  text-decoration: none;
}
.nav-link:hover::after {
  width: 100%;
  left: 50%;
  transform: translateX(-50%);
}

@media (max-width: 700px) {
  .navbar {
    flex-wrap: wrap;
    padding: 10px 24px 10px 8px;
  }
  .menu-btn {
    display: flex;
    margin-left: auto;
    margin-right: 0;
  }
  .nav-links {
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: linear-gradient(90deg, #3857ca 60%, #3A7CA5 100%);
    flex-direction: column;
    gap: 0;
    align-items: center;
    padding: 0;
    overflow: hidden;
    max-height: 0;
    transition: max-height 0.3s;
    z-index: 5;
  }
  .nav-links.open {
    max-height: 300px;
    padding: 10px 0;
  }
  .nav-link {
    width: 100%;
    padding: 14px 32px;
    font-size: 1.1rem;
    border-bottom: 1px solid rgba(255,255,255,0.1);
    text-align: center;
  }
}
</style>