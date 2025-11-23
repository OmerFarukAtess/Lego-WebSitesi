<template>
  <div class="qty-selector">
    <button class="qty-btn" @click="decrement" :disabled="modelValue <= 1">-</button>
    <input type="text" :value="modelValue" readonly class="qty-input" />
    <button class="qty-btn" @click="increment">+</button>
  </div>
</template>

<script setup>
/* eslint-disable no-undef */
const props = defineProps(['modelValue'])
const emit = defineEmits(['update:modelValue'])

const increment = () => emit('update:modelValue', props.modelValue + 1)
const decrement = () => {
  if (props.modelValue > 1) emit('update:modelValue', props.modelValue - 1)
}
</script>

<style scoped>
.qty-selector {
  display: flex;
  align-items: center;
  border: 1px solid #ccc;
  border-radius: 4px;
  width: 120px;
  height: 44px;
}
.qty-btn {
  width: 35px;
  height: 100%;
  background: #fff;
  border: none;
  cursor: pointer;
  font-size: 18px;
  color: #333;
}
.qty-btn:disabled { color: #ccc; cursor: default; }
.qty-input {
  flex: 1;
  text-align: center;
  border: none;
  font-weight: bold;
  font-size: 16px;
  width: 100%;
  outline: none;
}
</style>