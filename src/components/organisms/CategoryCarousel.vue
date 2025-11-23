<template>
  <div class="category-section-wrapper">
    
    <div class="category-box">
      
      <div 
        v-for="(cat, index) in categories" 
        :key="index"
        class="card-wrapper"
      >
        <CategoryCard 
          :image="cat.img"
          :name="cat.name"
        />
      </div>

    </div>
  </div>
</template>

<script setup>
import CategoryCard from '@/components/molecules/CategoryCard.vue'

// Görseller
import yeniImg from '@/assets/yeni-resim.png'
import ozelImg from '@/assets/özel-resim.png'
import firsatlarImg from '@/assets/fırsatlar-resim.png'
import tumSetlerImg from '@/assets/tüm-setler-resim.png'
import yetiskinImg from '@/assets/18-resim.png'
import f1Img from '@/assets/formula1-resim.png'
import oyunlarImg from '@/assets/oyunlar-resim.png'

const categories = [
  { name: 'Yeni', img: yeniImg },
  { name: 'Özel', img: ozelImg },
  { name: 'Fırsatlar', img: firsatlarImg },
  { name: 'Tüm Setler', img: tumSetlerImg },
  { name: '18+', img: yetiskinImg },
  { name: 'Formula 1', img: f1Img },
  { name: 'Oyunlar', img: oyunlarImg },
]
</script>

<style scoped>
/* 1. DIŞ SARMALAYICI */
.category-section-wrapper {
  width: 100%;
  display: flex;
  justify-content: center; /* İçindeki kutuyu sayfanın ortasına al */
  background-color: #fff; /* Yan taraflar beyaz kalsın */
  padding: 20px 0; 
}

/* 2. SİYAH KUTU (Sabit 1400px) */
.category-box {
  width: 100%;
  max-width: 100%; 
  
 
  background-color: #000; 
  
  /* Üst ve altta siyah boşluk görünmesi için padding */
  padding: 40px 20px; 
  
  display: flex;
  /* Kartlar arası boşluk (Siyah görünür) */
  gap: 5px; 
  
  /* Kartların yüksekliği */
  height: 350px; 
  
  
  box-sizing: content-box; 
}

/* 3. KART SARMALAYICI */
.card-wrapper {
  flex: 1; /* Alanı eşit paylaş */
  height: 100%;
  position: relative;
  transition: opacity 0.3s ease;
}

/* --- HOVER EFEKTLERİ --- */

/* Kutuya girince hepsi solsun */
.category-box:hover .card-wrapper {
  opacity: 0.5;
}

/* Seçili olan parlasın */
.category-box .card-wrapper:hover {
  opacity: 1;
  z-index: 2;
}
</style>