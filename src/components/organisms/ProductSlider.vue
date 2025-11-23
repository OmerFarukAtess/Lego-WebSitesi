<template>
  <div class="slider-container">
    
    <div class="slider-header">
      <h2 class="section-title">Sizin İçin Önerilenler</h2>
      
      <div class="nav-buttons">
        <button class="nav-btn" @click="scrollLeft">‹</button>
        <button class="nav-btn" @click="scrollRight">›</button>
      </div>
    </div>

    <div class="slider-track" ref="trackRef">
      <ProductCard 
        v-for="product in products" 
        :key="product.id" 
        :product="product" 
      />
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'
import { products } from '@/data/products.js'
import ProductCard from '@/components/molecules/ProductCard.vue'

const trackRef = ref(null)

// Kaydırma Fonksiyonları
const scrollLeft = () => {
  if (trackRef.value) {
    trackRef.value.scrollBy({ left: -300, behavior: 'smooth' })
  }
}

const scrollRight = () => {
  if (trackRef.value) {
    trackRef.value.scrollBy({ left: 300, behavior: 'smooth' })
  }
}
</script>

<style scoped>
.slider-container {
  max-width: 1200px;
  margin: 40px auto;
  padding: 0 20px;
  font-family: sans-serif;
}

.slider-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.section-title {
  font-size: 24px;
  font-weight: bold;
  color: #000;
}

.nav-buttons {
  display: flex;
  gap: 10px;
}

.nav-btn {
  width: 40px;
  height: 40px;
  border: 1px solid #000;
  border-radius: 50%;
  background: #fff;
  font-size: 24px;
  line-height: 1;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.nav-btn:hover {
  background: #f0f0f0;
}

/* --- KAYAN ALAN VE SCROLLBAR --- */
.slider-track {
  display: flex;
  gap: 20px;
  overflow-x: auto; /* Yatay scroll aktif */
  padding-bottom: 20px; /* Kartların altında scroll için boşluk */
  scroll-behavior: smooth;
  
  /* Firefox için Scrollbar Stili */
  scrollbar-width: thin;
  scrollbar-color: #ccc #f1f1f1;
}

/* Webkit (Chrome, Safari, Edge) Scrollbar Tasarımı */
.slider-track::-webkit-scrollbar {
  height: 8px; /* Çubuğun yüksekliği (Yatay olduğu için height verilir) */
}

.slider-track::-webkit-scrollbar-track {
  background: #f1f1f1; /* Yol rengi */
  border-radius: 4px;
}

.slider-track::-webkit-scrollbar-thumb {
  background: #ccc; /* Tutamaç rengi */
  border-radius: 4px;
  cursor: pointer;
}

.slider-track::-webkit-scrollbar-thumb:hover {
  background: #999; /* Üzerine gelince koyulaşsın */
}
</style>