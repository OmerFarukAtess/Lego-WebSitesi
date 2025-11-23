<template>
  <div class="hero-banner" :style="{ backgroundImage: `url(${heroImage})` }">
    <div class="hero-content">
      <h2 class="hero-title">İndirimde neler var?</h2>
      <p class="hero-desc">Popüler LEGO® setlerimizdeki güncel fırsatlara göz atın.</p>
      
      <button class="hero-btn">
        Şimdi Al <span class="arrow">›</span>
      </button>
    </div>
  </div>
</template>

<script setup>
import heroImage from '@/assets/anasayfa-resim.jpg'
</script>

<style scoped>
.hero-banner {
  width: 100%;
  height: 450px;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  display: flex;
  align-items: center;
  padding-left: 80px; /* Soldan boşluk */
  position: relative;
  background-color: #D01012; /* Resim yüklenmezse Lego kırmızısı */
  font-family: sans-serif;
}

.hero-content {
  max-width: 500px;
  color: #fff;
  /* Resim üzerindeki yazının okunurluğu için hafif gölge */
  text-shadow: 0 2px 10px rgba(0,0,0,0.3);
}

.hero-title {
  font-size: 42px;
  font-weight: bold;
  margin-bottom: 15px;
}

.hero-desc {
  font-size: 18px;
  margin-bottom: 30px;
  line-height: 1.4;
}

.hero-btn {
  background-color: #fff;
  color: #000;
  border: none;
  padding: 12px 25px;
  font-size: 16px;
  font-weight: bold;
  border-radius: 25px; 
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  transition: transform 0.2s;
  box-shadow: 0 4px 6px rgba(0,0,0,0.2);
}

.hero-btn:hover {
  transform: scale(1.05);
}

.arrow {
  font-size: 20px;
  font-weight: bold;
  line-height: 1;
}

@media (max-width: 900px) {
  .hero-banner {
    height: 350px;
    padding-left: 40px;
    background-position: right center; 
  }
  .hero-title { font-size: 32px; }
}
</style>