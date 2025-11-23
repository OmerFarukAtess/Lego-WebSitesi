<template>
  <div class="phone-molecule">
    <div class="flag-container">
      <img :src="flagIcon" alt="TR" class="flag-img" />
    </div>
    <BaseInput 
      :modelValue="modelValue" 
      @update:modelValue="$emit('update:modelValue', $event)"
      :placeholder="placeholder"
      type="tel"
      class="phone-input-field"
    />
  </div>
</template>

<script setup>
import BaseInput from '@/components/atoms/BaseInput.vue'
import flagIcon from '@/assets/trbayrak-icon.png' 

/* eslint-disable no-undef */
defineProps({
  modelValue: String,
  placeholder: String
})
defineEmits(['update:modelValue'])
</script>

<style scoped>
.phone-molecule {
  display: flex;
  align-items: center;
  border: 1px solid #ccc;
  border-radius: 4px;
  overflow: hidden;
  height: 44px; 
}

.phone-molecule:focus-within {
  border-color: #000;
}

.flag-container {
  background-color: #f4f4f4;
  padding: 0 10px;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  border-right: 1px solid #ccc;
}

.flag-img {
  width: 24px;
  height: auto;
  display: block;
}

/* İçerideki BaseInput'un kenarlıklarını kaldırıyoruz */
:deep(.phone-input-field) {
  border: none !important;
  border-radius: 0;
  height: 100%;
}

:deep(.phone-input-field:focus) {
  box-shadow: none;
}
</style>