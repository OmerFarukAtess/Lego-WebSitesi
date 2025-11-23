<template>
  <button :class="['lego-btn', variant]">
    <span v-if="icon" class="icon">{{ icon }}</span>
    <slot />
  </button>
</template>

<script setup>
/* eslint-disable no-undef */
defineProps({//dışarıdan hangi değişkenlerin alınacağını belirtir
  variant: {
    type: String,
    default: 'primary',
  },
  icon: {
    type: String,
    default: ''
  }
})
</script>

<style scoped>
.lego-btn {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer; /*mousenin butona gelince el işaretine dönüşmesini sağlar */
  font-weight: bold; /*yazıyı kalın yapar */
  font-size: 14px;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  transition: transform 0.1s;
}

.lego-btn:active { transform: scale(0.98); }

.primary {
  background-color: #B3D4FA;
  color: #000;
}

.secondary {
  background-color: #fff;
  color: #e3000b;
  border: 1px solid #eee;
}

.ghost {
  background-color: transparent;
  color: #000;
}
</style>