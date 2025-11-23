<template>
  <div class="select-container">
    <select 
      class="base-select" 
      :value="modelValue" 
      @change="$emit('update:modelValue', $event.target.value)"
    >
      <option value="" disabled selected>{{ placeholder }}</option>
      <slot /> </select>
    <span class="arrow">▼</span>
  </div>
</template>

<script setup>
/* eslint-disable no-undef */
defineProps({
  modelValue: [String, Number],
  placeholder: {
    type: String,
    default: 'Seçiniz'
  }
})
defineEmits(['update:modelValue'])/*Veri değiştiğinde dışarıya update:modelValue sinyali göndereceğimizi belirtiriz. */
</script>

<style scoped>
.select-container {
  position: relative;
  width: 100%;
}

.base-select {
  width: 100%;
  padding: 12px 16px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  appearance: none; /* Varsayılan oku gizle */
  background-color: #fff;
  color: #333;
  cursor: pointer;
}

.base-select:focus {
  border-color: #000;/*tıklanınca kenarlıklar siyah olması için */
  outline: none;
}

/* Özel ok ikonu */
.arrow {
  position:absolute;
  right: 15px;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  font-size: 10px;/*ok büyüklüğü */
  color: #666;
}
</style>