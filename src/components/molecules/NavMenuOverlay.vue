<template>
  <div v-if="isOpen" class="menu-overlay">
    
    <div class="main-content">
      <div class="header-row">
        <button class="close-btn" @click="$emit('close')">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line></svg>
        </button>
      </div>

      <ul class="link-list">
        <li v-for="(item, index) in links" :key="index" class="link-item">
          <a 
            href="#" 
            class="menu-link"
            :class="{ 'active': activeItemId === item.id }"
            @click.prevent="selectItem(item)"
          >
            <span>{{ item.text }}</span>
            <span v-if="item.children" class="arrow">›</span>
          </a>
        </li>
      </ul>
    </div>

    <div 
      class="sub-panel" 
      v-if="activeChildren && activeChildren.length"
    >
      <div class="sub-header">
        <h4 class="sub-title">{{ activeTitle }}</h4>
      </div>
      
      <ul class="sub-link-list">
        <li v-for="(child, cIndex) in activeChildren" :key="cIndex" class="sub-item">
          <a href="#" class="sub-link">{{ child }}</a>
        </li>
      </ul>
    </div>

  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'

/* eslint-disable no-undef */
const props = defineProps({
  isOpen: Boolean,
  links: {
    type: Array,
    default: () => []
  }
})

defineEmits(['close'])

const activeItemId = ref(null)

const activeChildren = computed(() => {
  const item = props.links.find(l => l.id === activeItemId.value)
  return item ? item.children : null
})

const activeTitle = computed(() => {
  const item = props.links.find(l => l.id === activeItemId.value)
  return item ? item.subTitle || item.text : ''
})

const selectItem = (item) => {
  if (item.children) {
    activeItemId.value = item.id
  } else {
    activeItemId.value = null
  }
}

watch(() => props.isOpen, (newVal) => {
  if (!newVal) activeItemId.value = null
})
</script>

<style scoped>
/* --- ANA KUTU --- */
.menu-overlay {
  position: absolute;
  top: 100%; 
  left: 0;
  width: 40%;
  background-color: #fff;
  z-index: 100; 
  padding: 20px 40px 100% 40px;
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
  border-top: 1px solid #eee;
  animation: slideDown 0.3s ease-out;
}

@keyframes slideDown {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}

/* İçerikleri sağa yaslama */
.main-content {
  display: flex;
  flex-direction: column;
  align-items: flex-end; 
  padding-right: 20px;   
}

.header-row {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 10px;
  width: 100%;
}

.close-btn {
  background: none; border: none; cursor: pointer; padding: 5px; color: #333;
}
.close-btn:hover { transform: scale(1.1); color: #000; }

.link-list { 
  list-style: none; 
  padding: 0; 
  margin: 0; 
  min-width: 220px;
}

.link-item { margin-bottom: 5px; }

.menu-link {
  text-decoration: none;
  color: #1f1f1f;
  font-size: 15px;
  font-weight: bold;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 5px 4px;
  border-radius: 4px;
  transition: all 0.1s;
}

.menu-link:hover, .menu-link.active {
  background-color: transparent; 
  color: #000; 
  text-decoration: underline; 
}

.arrow { font-size: 18px; font-weight: bold; color: #999; }

.menu-link:hover .arrow, .menu-link.active .arrow { color: #000; }

/* --- YAN PANEL --- */
.sub-panel {
  position: absolute;
  top: 0;
  left: 100%; 
  
  width: 600px; 
  min-height: 100%; 
  
  background-color: #fff;
  border: 1px solid #eee;
  border-left: none; 
  box-shadow: 5px 10px 20px rgba(0,0,0,0.1);
  border-radius: 0 8px 8px 0; 
  
  padding: 30px;
  margin-left: 1px; 
  
  animation: slideRight 0.2s ease-out;
}

@keyframes slideRight {
  from { opacity: 0; transform: translateX(-10px); }
  to { opacity: 1; transform: translateX(0); }
}

.sub-header {
  margin-bottom: 20px;
  border-bottom: 1px solid #eee;
  padding-bottom: 10px;
}

.sub-title {
  font-size: 16px;
  font-weight: bold;
  margin: 0;
  color: #000;
}

.sub-link-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  grid-template-columns: repeat(3, 1fr); 
  gap: 12px 20px;
}

.sub-link {
  text-decoration: none;
  color: #333;
  font-size: 13px;
  transition: color 0.2s;
  display: block; 
}

.sub-link:hover {
  color: #000; 
  text-decoration: underline;
}
</style>