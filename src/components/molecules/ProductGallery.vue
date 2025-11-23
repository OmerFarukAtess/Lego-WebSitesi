<template>
  <div class="gallery-wrapper">
    <div class="thumbnails">
      <div 
        v-for="(img, index) in images" 
        :key="index" 
        class="thumb-item"
        :class="{ active: selectedImage === img }"
        @click="selectedImage = img"
      >
        <img :src="img" class="thumb-img" />
      </div>
    </div>

    <div 
      class="main-image-container" 
      ref="containerRef"
      @mouseenter="showZoom = true"
      @mouseleave="showZoom = false"
      @mousemove="handleMouseMove"
    >
      <img :src="selectedImage" alt="Ürün Resmi" class="main-img" />

      <button class="gallery-nav prev" @click.stop="prevImage">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="15 18 9 12 15 6"></polyline>
        </svg>
      </button>

      <button class="gallery-nav next" @click.stop="nextImage">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <polyline points="9 18 15 12 9 6"></polyline>
        </svg>
      </button>

      <div 
        v-show="showZoom" 
        class="zoom-lens"
        :style="{ top: lensTop + 'px', left: lensLeft + 'px' }"
      ></div>

      <div 
        v-show="showZoom" 
        class="zoom-result"
        :style="{ 
          backgroundImage: `url(${selectedImage})`,
          backgroundPosition: bgPosition 
        }"
      ></div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'

/* eslint-disable no-undef */
const props = defineProps({ images: Array })
const selectedImage = ref(props.images ? props.images[0] : '')

// Zoom Değişkenleri
const showZoom = ref(false)
const containerRef = ref(null)
const lensTop = ref(0)
const lensLeft = ref(0)
const bgPosition = ref('0% 0%')

watch(() => props.images, (newVal) => {
  if (newVal && newVal.length) selectedImage.value = newVal[0]
}, { immediate: true })

// Resim Değiştirme
const nextImage = () => {
  const currentIndex = props.images.indexOf(selectedImage.value)
  const nextIndex = (currentIndex + 1) % props.images.length
  selectedImage.value = props.images[nextIndex]
}

const prevImage = () => {
  const currentIndex = props.images.indexOf(selectedImage.value)
  const prevIndex = (currentIndex - 1 + props.images.length) % props.images.length
  selectedImage.value = props.images[prevIndex]
}

// Zoom Mantığı
const handleMouseMove = (e) => {
  const container = containerRef.value
  if (!container) return

  const { left, top, width, height } = container.getBoundingClientRect()
  
  let x = e.clientX - left
  let y = e.clientY - top

  const lensSize = 150
  const halfLens = lensSize / 2

  let posX = x - halfLens
  let posY = y - halfLens

  const maxPosX = width - lensSize
  const maxPosY = height - lensSize

  if (posX < 0) posX = 0
  if (posY < 0) posY = 0
  if (posX > maxPosX) posX = maxPosX
  if (posY > maxPosY) posY = maxPosY

  lensLeft.value = posX
  lensTop.value = posY

  const xPercent = (posX / maxPosX) * 100
  const yPercent = (posY / maxPosY) * 100

  bgPosition.value = `${xPercent}% ${yPercent}%`
}
</script>

<style scoped>
.gallery-wrapper {
  display: flex;
  gap: 15px;
  height: 350px;
}

.thumbnails {
  display: flex;
  flex-direction: column;
  gap: 10px;
  width: 80px;
  overflow-y: auto;
  padding-right: 5px;
}
.thumbnails::-webkit-scrollbar { width: 5px; }
.thumbnails::-webkit-scrollbar-track { background: #f1f1f1; }
.thumbnails::-webkit-scrollbar-thumb { background: #ccc; border-radius: 4px; }

.thumb-item {
  width: 100%;
  height: 60px;
  border: 1px solid transparent;
  cursor: pointer;
  opacity: 0.7;
  transition: all 0.2s;
  flex-shrink: 0;
}
.thumb-item.active { border-bottom: 2px solid #000; opacity: 1; }
.thumb-img { width: 100%; height: 100%; object-fit: contain; }

.main-image-container {
  flex: 1;
  position: relative;
  background: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #eee;
  cursor: default; 
}

.main-img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

/* --- OK BUTONLARI  --- */
.gallery-nav {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  width: 40px;
  height: 40px;
  border-radius: 50%;
  
  
  background-color: #fff; 
  border: 1px solid #ccc;
  color: #333;
  
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  
 
  z-index: 999; 
  
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
  transition: all 0.2s;
}

.gallery-nav:hover {
  background-color: #f5f5f5;
  box-shadow: 0 4px 12px rgba(0,0,0,0.3);
}

.prev { left: 15px; }
.next { right: 15px; }

.zoom-lens {
  position: absolute;
  width: 150px;
  height: 150px;
  background-color: rgba(255, 255, 255, 0.4);
  border: 1px solid #999;
  pointer-events: none;
  z-index: 10;
}

.zoom-result {
  position: absolute;
  width: 350px;
  height: 350px;
  left: 105%;
  top: 0;
  border: 1px solid #ccc;
  background-color: #fff;
  background-repeat: no-repeat;
  background-size: 250%; 
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
  z-index: 100;
  opacity: 0;
  animation: fadeIn 0.2s forwards;
}

@keyframes fadeIn {
  to { opacity: 1; }
}
</style>