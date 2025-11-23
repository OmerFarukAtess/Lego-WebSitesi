<template>
  <div class="product-detail-container" v-if="product">
    
    <div class="product-top-section">
      
      <div class="left-col">
        <div class="unified-box">
          <div class="gallery-area">
            <ProductGallery :images="product.images" />
          </div>

          <div class="horizontal-divider"></div>

          <div class="info-grid">
            <div class="info-cell">
              <img :src="ageIcon" alt="Yaş" class="cell-icon" />
              <div class="cell-text">
                <strong>{{ product.age }}</strong>
                <span>Yaş</span>
              </div>
            </div>
            
            <div class="info-cell">
              <img :src="pieceIcon" alt="Parça" class="cell-icon" />
              <div class="cell-text">
                <strong>{{ product.pieces }}</strong>
                <span>Parça</span>
              </div>
            </div>
            
            <div class="info-cell">
              <img :src="tagIcon" alt="Öğe" class="cell-icon" />
              <div class="cell-text">
                <strong>{{ product.itemNumber }}</strong>
                <span>Öğe</span>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="right-col">
        
        <div class="rating-row">
          <span class="stars">★★★★★</span>
          <a href="#" class="review-link">Yorumlar</a>
        </div>

        <h1 class="product-title">{{ product.name }}</h1>
        
        <div class="price-row">
          <span class="price">{{ formatPrice(product.price) }} {{ product.currency }}</span>
        </div>

        <div class="stock-status">
          <span class="status-dot"></span> {{ product.stockStatus }}
        </div>

        <div class="purchase-area">
          <div class="qty-wrapper">
            <QuantitySelector v-model="quantity" />
          </div>
          
          <div class="button-wrapper">
            <BaseButton variant="primary" class="add-cart-btn">
              <img :src="bagIcon" class="btn-icon" alt="Sepet" />
              Sepete Ekle
            </BaseButton>
            
            <button class="wishlist-btn">♡</button>
          </div>
        </div>

        <div class="warning-box">
          <p class="warning-text">
            Uyarı! Boğulma tehlikesi (havasızlıktan). Küçük parçalar.
          </p>
          <div class="warn-icon">0-3</div>
        </div>

        <div class="info-links">
          <a href="#">
            <span>Teslimatlar ve İadeler</span>
            <span class="arrow">›</span>
          </a>
          <a href="#">
            <span>Yapım Talimatları</span>
            <span class="arrow">›</span>
          </a>
        </div>
      </div>
    </div>

    <div class="details-accordion">
      <AccordionItem title="Özellikler">
        <ul>
          <li v-for="(feature, idx) in product.features" :key="idx">{{ feature }}</li>
        </ul>
      </AccordionItem>
      <AccordionItem title="Ürün Açıklaması">
        {{ product.description }}
      </AccordionItem>
      <AccordionItem title="Ödeme Seçenekleri">
        Kredi kartı, havale ve taksit seçenekleri...
      </AccordionItem>
      <AccordionItem title="Müşteri Yorumları">
        Henüz yorum yok.
      </AccordionItem>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { products } from '@/data/products.js'

import BaseButton from '@/components/atoms/BaseButton.vue'
import ProductGallery from '@/components/molecules/ProductGallery.vue'
import QuantitySelector from '@/components/molecules/QuantitySelector.vue'
import AccordionItem from '@/components/molecules/AccordionItem.vue'

import ageIcon from '@/assets/age.png'
import pieceIcon from '@/assets/piece.png'
import tagIcon from '@/assets/tag.png'
import bagIcon from '@/assets/shoppingbag-icon.png'

const product = computed(() => products[0])
const quantity = ref(1)

const formatPrice = (value) => {
  if (!value) return '0,00';
  return value.toLocaleString('tr-TR', { minimumFractionDigits: 2 })
}
</script>

<style scoped>
.product-detail-container {
  max-width: 1000px; 
  margin: 0 auto;
  padding: 30px 20px;
  font-family: sans-serif;
  color: #1f1f1f;
}

.product-top-section {
  display: flex;
  gap: 30px; 
  margin-bottom: 40px;
}

/* --- SOL KOLON --- */
.left-col { flex: 1.5; }

.unified-box {
  border: 1px solid #dcdcdc;
  border-radius: 4px;
}

.gallery-area {
  padding: 10px; 
  background: #fff;
}

.horizontal-divider {
  height: 1px;
  background-color: #dcdcdc;
  width: 100%;
}

.info-grid {
  display: flex;
  background-color: #fcfcfc;
  justify-content: space-evenly;
}

.info-cell {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 15px 5px; 
  border-right: 1px solid #dcdcdc;
}
.info-cell:last-child { border-right: none; }

.cell-icon { width: 28px; height: 28px; object-fit: contain; } 
.cell-text { text-align: center; }
.cell-text strong { display: block; font-size: 16px; margin-bottom: 2px; } 
.cell-text span { font-size: 11px; color: #555; }

/* --- SAĞ KOLON --- */
.right-col {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.rating-row {
  color: #fd8024;
  font-size: 12px;
  font-weight: bold;
  margin-bottom: 8px;
}
.review-link { color: #333; text-decoration: underline; margin-left: 5px; }

/* Ürün Başlığı (Küçültüldü) */
.product-title {
  font-size: 24px;
  line-height: 1.2;
  margin-bottom: 8px;
  font-weight: 500;
  color: #000;
}

/* Fiyat (Küçültüldü) */
.price-row { margin-bottom: 10px; }
.price { font-size: 22px; font-weight: bold; } 

.stock-status {
  display: flex; align-items: center; gap: 5px; color: #008535; font-weight: bold; font-size: 12px; margin-bottom: 20px;
}
.status-dot { width: 6px; height: 6px; background: #008535; border-radius: 50%; }

/* Satın Alma Alanı */
.purchase-area { display: flex; flex-direction: column; gap: 10px; margin-bottom: 20px; }
.button-wrapper { display: flex; gap: 8px; align-items: center; }

/* Sepet Butonu (Daha Kompakt) */
.add-cart-btn {
  flex: 1;
  background-color: #FD8024 !important;
  color: #fff !important;
  height: 44px; 
  justify-content: center;
  font-size: 14px;
  border-radius: 22px !important;
  display: flex;
  align-items: center;
  gap: 8px;
}
.add-cart-btn:hover { background-color: #e36f1c !important; }

.btn-icon {
  width: 16px; height: 16px; object-fit: contain;
  filter: brightness(0) invert(1);
}

.wishlist-btn {
  width: 44px; height: 44px; 
  border: 1px solid #ccc;
  border-radius: 50%;
  background: #fff;
  font-size: 20px;
  cursor: pointer;
  color: #006DB7;
}

/* Uyarı Kutusu */
.warning-box {
  display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; gap: 15px;
}
.warning-text { font-size: 11px; color: #333; line-height: 1.4; font-weight: bold; }
.warn-icon {
  width: 28px; height: 28px; 
  border: 2px solid #D01012; border-radius: 50%; color: #D01012;
  display: flex; align-items: center; justify-content: center; font-weight: bold; font-size: 9px; flex-shrink: 0;
}

/* Linkler */
.info-links { border-top: 2px solid #e0e0e0; }
.info-links a {
  display: flex; justify-content: space-between; align-items: center;
  padding: 15px 0; 
  border-bottom: 2px solid #e0e0e0;
  color: #1f1f1f; text-decoration: none; font-weight: bold; font-size: 13px; transition: color 0.2s;
}
.info-links a:hover { color: #006DB7; }
.arrow { font-size: 16px; font-weight: bold; }

.details-accordion { border-top: 1px solid #eee; }

@media (max-width: 900px) {
  .product-top-section { flex-direction: column; }
}
</style>