<template>
  <div class="password-molecule">
    <BaseInput
      :modelValue="modelValue"
      @update:modelValue="$emit('update:modelValue', $event)"
      :type="showPassword ? 'text' : 'password'"
      :placeholder="placeholder"
      class="nested-input" 
    />

    <button type="button" class="toggle-btn" @click="showPassword = !showPassword">
      <svg v-if="!showPassword" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path><circle cx="12" cy="12" r="3"></circle></svg>
      <svg v-else width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#666" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07a3 3 0 1 1-4.24-4.24"></path><line x1="1" y1="1" x2="23" y2="23"></line></svg>
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import BaseInput from '@/components/atoms/BaseInput.vue'

/* eslint-disable no-undef */
defineProps({
  modelValue: String,
  placeholder: String
})
defineEmits(['update:modelValue'])

const showPassword = ref(false)
</script>

<style scoped>
.password-molecule {
  display: flex;
  align-items: center;
  border: 1px solid #ccc;
  border-radius: 4px;
  background-color: #fff;
  overflow: hidden;
  height: 44px;
  transition: border-color 0.2s;
}

.password-molecule:focus-within {
  border-color: #000;
}

/* :deep() seçicisi, scoped stil içinde alt bileşenin stillerini değiştirmemizi sağlar */
:deep(.nested-input) {
  border: none !important; /* Atomun kendi border'ını kaldır */
  border-radius: 0;
  height: 100%;
  background: transparent; /* Arkaplanı şeffaf yap */
}

:deep(.nested-input:focus) {
  border: none !important; /* Odaklanınca da border gelmesin */
  box-shadow: none;
}

.toggle-btn {
  background: #f4f4f4;
  border: none;
  border-left: 1px solid #ccc;
  width: 44px;
  height: 100%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0; /* Butonun sıkışmasını engeller */
}

.toggle-btn:hover {
  background: #e0e0e0;
}
</style>