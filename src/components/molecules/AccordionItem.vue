<template>
  <div class="accordion-item">
    <button class="accordion-header" @click="isOpen = !isOpen">
      <span class="title">{{ title }}</span>
      <div class="icon-wrapper">
        <span class="icon">{{ isOpen ? '−' : '+' }}</span>
      </div>
    </button>
    
    <div v-show="isOpen" class="accordion-content">
      <slot />
    </div>
  </div>
</template>

<script setup>
/* eslint-disable no-undef */
import { ref } from 'vue'

defineProps({
  title: String
})

const isOpen = ref(false)
</script>

<style scoped>
.accordion-item {
  background-color: #F2F2F2;
  
  /* Belirgin gri çizgiler */
  border-top: 1px solid #e0e0e0;
  border-bottom: 1px solid #e0e0e0;
  
  margin-top: -1px;
  
  position: relative;
  z-index: 1;
}

/* Açıldığında z-index artır ki çizgiler düzgün görünsün */
.accordion-item:focus-within {
  z-index: 2;
  border-color: #ccc;
}

.accordion-header {
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px; 
  background: none;
  border: none;
  cursor: pointer;
  text-align: left;
  transition: background 0.2s;
}

.accordion-header:hover {
  background-color: #f0f0f0; /* Hafif hover efekti */
}

.title {
  font-weight: bold;
  font-size: 15px;
  color: #1f1f1f;
}

.icon-wrapper {
  width: 24px;
  height: 24px;
  background: #fff; /* İkonun arkası beyaz */
  border-radius: 50%; /* Yuvarlak */
  border: 1px solid #ccc;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon {
  font-size: 16px;
  font-weight: bold;
  color: #333;
  line-height: 1;
  margin-top: -1px; /* Optik hizalama */
}

.accordion-content {
  padding: 0 20px 20px 20px;
  color: #555;
  line-height: 1.6;
  font-size: 14px;
}
</style>