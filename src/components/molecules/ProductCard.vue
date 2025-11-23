<template>
  <div class="product-card">
    
    <div class="badge-container">
      <div v-if="product.isExclusive" class="badge exclusive-badge">
        Sadece Burada
      </div>
      
      <div v-if="product.isNew" class="badge new-badge">
        Yeni
      </div>
      
      <div v-if="product.discount" class="badge discount-badge">
        %{{ product.discount }}
      </div>
    </div>

    <button class="heart-btn">
      <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#000" stroke-width="1.5"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path></svg>
    </button>

    <div 
      class="img-container" 
      @mouseenter="isHovered = true" 
      @mouseleave="isHovered = false"
    >
      <img 
        :src="currentImage" 
        :alt="product.name" 
        class="card-img" 
      />
    </div>

    <div class="card-info">
      
      <div class="meta-row">
        <div class="meta-item">
          <img :src="ageIcon" class="meta-icon" />
          <span>{{ product.age }}</span>
        </div>
        <div class="meta-item">
          <img :src="pieceIcon" class="meta-icon" />
          <span>{{ product.pieces }}</span>
        </div>
      </div>

      <h3 class="card-title">{{ product.name }}</h3>

      <div class="price-section">
        <span v-if="product.oldPrice" class="old-price">
          {{ formatPrice(product.oldPrice) }} TL
        </span>
        <span class="current-price" :class="{'discounted': product.oldPrice}">
          {{ formatPrice(product.price) }} TL
        </span>
      </div>

      <BaseButton variant="primary" class="card-btn">
        <img :src="bagIcon" class="btn-icon" alt="" />
        Sepete Ekle
      </BaseButton>

    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import BaseButton from '@/components/atoms/BaseButton.vue'

// İkonlar
import ageIcon from '@/assets/age.png'
import pieceIcon from '@/assets/piece.png'
import bagIcon from '@/assets/shoppingbag-icon.png'

/* eslint-disable no-undef */
const props = defineProps({
  product: {
    type: Object,
    required: true
  }
})

const isHovered = ref(false)

const currentImage = computed(() => {
  if (isHovered.value && props.product.images && props.product.images.length > 1) {
    return props.product.images[1]
  }
  return props.product.images[0]
})

const formatPrice = (value) => {
  if (!value) return ''
  return value.toLocaleString('tr-TR', { minimumFractionDigits: 2 })
}
</script>

<style scoped>
.product-card {
  width: 280px;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  background: #fff;
  position: relative;
  padding: 15px;
  display: flex;
  flex-direction: column;
  transition: box-shadow 0.2s;
  flex-shrink: 0;
}

.product-card:hover {
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

/* --- ETİKETLER (BADGES) --- */
.badge-container {
  position: absolute;
  top: 10px;
  right: 10px;
  display: flex;
  flex-direction: column; /* Alt alta diz */
  gap: 5px; /* Aralarında boşluk */
  align-items: flex-end; /* Sağa yasla */
  z-index: 2;
}

.badge {
  padding: 4px 8px;
  font-size: 12px;
  font-weight: bold;
  text-transform: uppercase; 
  color: #000;
  border-radius: 2px;
}

.exclusive-badge {
  background-color: #FFD502; /* Lego Sarısı */
}

.new-badge {
  background-color: #FFD502; /* Lego Sarısı */
}

.discount-badge {
  background-color: #D01012; /* İndirim Kırmızısı */
  color: #fff;
}

/* Favori Butonu */
.heart-btn {
  position: absolute;
  top: 10px;
  left: 10px;
  background: #f8f8f8; /* Görselde hafif gri bir zemin var */
  border: none;
  border-radius: 50%;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  z-index: 2;
}

.heart-btn:hover {
  background: #e0e0e0;
}

.img-container {
  height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 15px;
  cursor: pointer;
}

.card-img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  transition: opacity 0.2s ease-in-out;
}

.card-info {
  display: flex;
  flex-direction: column;
  gap: 10px;
  flex: 1;
}

.meta-row {
  display: flex;
  gap: 15px;
  font-size: 12px;
  color: #555;
}

.meta-item {
  display: flex;
  align-items: center;
  gap: 5px;
  font-weight: bold;
}

.meta-icon {
  width: 16px;
  height: 16px;
  object-fit: contain;
}

.card-title {
  font-size: 14px;
  font-weight: bold;
  line-height: 1.4;
  height: 40px;
  overflow: hidden;
  margin: 0;
  color: #000;
}

.price-section {
  display: flex;
  flex-direction: column;
  margin-bottom: 10px;
}

.old-price {
  text-decoration: line-through;
  color: #757575;
  font-size: 12px;
}

.current-price {
  font-weight: bold;
  font-size: 16px;
  color: #000;
}
.current-price.discounted {
  color: #D01012;
}

.card-btn {
  width: 100%;
  justify-content: center;
  background-color: #F37021 !important; 
  color: #000 !important; 
  font-weight: bold;
  border-radius: 20px !important;
  height: 40px;
  font-size: 14px;
  margin-top: auto;
  display: flex;
  align-items: center;
  gap: 8px;
}

.card-btn:hover {
  background-color: #e36f1c !important;
}

.btn-icon {
  width: 16px;
  height: 16px;
  object-fit: contain;
  
}
</style>