<template>
  <div class="shopping-cart-page">
    
    <div v-if="cartItems.length > 0">
      <h1 class="page-title">Sepetim ({{ currentQuantity }})</h1>

      <div class="cart-layout">
        <div class="left-column">
          <div class="stock-label">Şimdi mevcut</div>
          
          <div v-for="(item, index) in cartItems" :key="item.id">
            <CartItem 
              :product="item" 
              @update-quantity="handleQuantityUpdate"
              @remove-item="removeItem(index)" 
            />
          </div>
        </div>

        <div class="right-column">
          <OrderSummary :totalPrice="totalCartPrice" />
        </div>
      </div>
    </div>

    <div v-else class="empty-state-container">
      <p class="empty-text">Sepetinizde Ürün Bulunmamaktadır</p>
      
      <BaseButton class="continue-btn">
        Alışverişe Devam Et
      </BaseButton>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { products } from '@/data/products.js'

import CartItem from '@/components/molecules/CartItem.vue'
import OrderSummary from '@/components/molecules/OrderSummary.vue'
import BaseButton from '@/components/atoms/BaseButton.vue'

// Başlangıçta 1 ürün var (Dizi olarak tutuyoruz)
const cartItems = ref([ products[0] ]) 

const currentQuantity = ref(1)

const handleQuantityUpdate = (newQty) => {
  currentQuantity.value = newQty
}

// ÜRÜN SİLME FONKSİYONU
const removeItem = (index) => {
  // Diziden ürünü sil
  cartItems.value.splice(index, 1)
  // Adedi sıfırla
  currentQuantity.value = 0
}

const totalCartPrice = computed(() => {
  if (cartItems.value.length === 0) return 0
  return cartItems.value[0].price * currentQuantity.value
})
</script>

<style scoped>
.shopping-cart-page {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: sans-serif;
  color: #1f1f1f;
}

/* --- BOŞ SEPET STİLLERİ --- */
.empty-state-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 100px 0; /* Dikey ortalama için boşluk */
  gap: 30px; /* Yazı ile buton arası boşluk */
}

.empty-text {
  font-size: 22px;
  color: #333;
  font-weight: normal; 
}

/* Özel Buton Stili */
.continue-btn {
  background-color: #1F1532 !important; /* Koyu Mor/Lacivert */
  color: #fff !important;
  padding: 15px 40px !important;
  font-size: 16px !important;
  border-radius: 4px !important;
  font-weight: bold;
  justify-content: center;
}

.continue-btn:hover {
  opacity: 0.9;
}

/* --- DOLU SEPET STİLLERİ --- */
.page-title {
  font-size: 24px;
  font-weight: bold;
  margin-bottom: 20px;
}

.cart-layout {
  display: flex;
  gap: 40px;
  align-items: flex-start;
}

.left-column { flex: 2; background: #fff; }

.stock-label {
  color: #008535;
  font-weight: bold;
  font-size: 14px;
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 1px solid #eee;
}

.right-column { flex: 1; background: #fff; position: sticky; top: 20px; }

@media (max-width: 900px) {
  .cart-layout { flex-direction: column; }
  .left-column, .right-column { width: 100%; }
}
</style>