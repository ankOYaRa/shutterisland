<template>
  <section class="price-list-section">
    <h2>PRICE LIST</h2>
    <div class="price-list-wrapper">
      <div class="price-card">
        <div class="price-title">
          <span class="type">LANDSCAPE PHOTOGRAPHY</span>
          <span class="price">IDR 400.000</span>
        </div>
        <p>
          For land photos, we will provide the best quality. We will send all your photos.
        </p>
      </div>
      <div class="price-card">
        <div class="price-title">
          <span class="type">LANDSCAPE VIDEOGRAPHY</span>
          <span class="price">IDR 700.000</span>
        </div>
        <p>
          We will send all land videos with the best quality that we have and if there are special video requests such as slow motion and so on, you can communicate with us.
        </p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.price-list-section {
  background: #fff;
  padding: 32px 0;
  text-align: center;
}
.price-list-section h2 {
  font-size: 2rem;
  letter-spacing: 0.2em;
  font-weight: 700;
  margin-bottom: 32px;
}
.price-list-wrapper {
  display: flex;
  justify-content: center;
  margin: 0 auto;
}
.price-card {
  max-width: 500px;
  margin: 0 auto;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 16px rgba(0,0,0,0.08);
  padding: 32px 24px;
  text-align: left;
}
.price-title {
  margin-bottom: 16px;
}
.price {
  color: #00cfff;
  font-weight: 700;
  font-size: 1.2rem;
  letter-spacing: 0.1em;
  display: block;
}
.type {
  font-size: 1.3rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  display: block;
  color: #222;
  margin-top: 4px;
}
.price-card p {
  color: #666;
  font-size: 1rem;
  margin: 0;
}
@media (max-width: 600px) {
  .price-list-wrapper {
    flex-direction: column;
    align-items: center;
    gap: 20px;
  }
  .price-card {
    padding: 20px 8px;
    font-size: 0.95rem;
  }
  .price-list-section h2 {
    font-size: 1.2rem;
  }
}
</style>