<template>
  <div class="category-card">
    <img :src="image" :alt="name" class="cat-img" />
  </div>
</template>

<script setup>
/* eslint-disable no-undef */
defineProps({
  image: String,
  name: String
})
</script>

<style scoped>
.category-card {
  width: 100%;
  height: 100%;
  position: relative;
  cursor: pointer;
  /* Hover geçişleri için */
  transition: opacity 0.3s ease;
}

.cat-img {
  width: 100%;
  height: 100%;
  /* ÖNEMLİ DEĞİŞİKLİK: 'cover' yerine 'fill' yapıyoruz. 
     Böylece resim kutuya tam yayılır, kesilmez. */
  object-fit: fill; 
  display: block;
}
</style>