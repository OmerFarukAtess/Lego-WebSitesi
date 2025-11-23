<template>
  <div class="cart-item">
    <div class="image-container">
      <img 
        v-if="product.images && product.images.length" 
        :src="product.images[0]" 
        :alt="product.name" 
        class="product-img" 
      />
    </div>

    <div class="content-container">
      <div class="row-top">
        <h3 class="product-name">{{ product.itemNumber }} {{ product.name }}</h3>
        
        <button class="trash-btn" @click="$emit('remove-item')">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#006DB7" stroke-width="2">
            <polyline points="3 6 5 6 21 6"></polyline>
            <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path>
          </svg>
        </button>
      </div>

      <div class="row-bottom">
        <span class="price">{{ formatPrice(product.price) }} {{ product.currency }}</span>
        
        <div class="actions-group">
          <QuantitySelector v-model="quantity" />
          
          <button class="heart-btn">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#000" stroke-width="1.5">
              <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"></path>
            </svg>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import QuantitySelector from '@/components/molecules/QuantitySelector.vue'

/* eslint-disable no-undef */
defineProps({
  product: {
    type: Object,
    required: true
  }
})

// 'remove-item' olayını burada tanımlıyoruz
const emit = defineEmits(['update-quantity', 'remove-item'])

const quantity = ref(1)

watch(quantity, (newVal) => {
  emit('update-quantity', newVal)
})

const formatPrice = (value) => {
  if (!value) return '0,00'
  return value.toLocaleString('tr-TR', { minimumFractionDigits: 2 })
}
</script>

<style scoped>
.cart-item {
  display: flex;
  gap: 20px;
  padding: 20px 0;
  border-bottom: 1px solid #eee;
  background: #fff;
  align-items: flex-start;
}
.image-container { width: 100px; height: 80px; flex-shrink: 0; display: flex; align-items: center; justify-content: center; }
.product-img { width: 100%; height: 100%; object-fit: contain; }
.content-container { flex: 1; display: flex; flex-direction: column; justify-content: space-between; min-height: 80px; }
.row-top { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 15px; }
.product-name { font-size: 15px; font-weight: 500; color: #1f1f1f; margin: 0; line-height: 1.4; max-width: 90%; }
.trash-btn { background: none; border: none; cursor: pointer; padding: 0 5px; display: flex; align-items: center; }
.row-bottom { display: flex; justify-content: space-between; align-items: center; }
.price { font-weight: bold; font-size: 16px; color: #000; }
.actions-group { display: flex; align-items: center; gap: 10px;margin-right: 100px; }
.heart-btn { width: 40px; height: 40px; border: 1px solid #e0e0e0; border-radius: 50%; background: #fff; display: flex; align-items: center; justify-content: center; cursor: pointer; transition: all 0.2s; }
.heart-btn:hover { background-color: #f5f5f5; }
:deep(.qty-selector) { height: 40px; }
</style>