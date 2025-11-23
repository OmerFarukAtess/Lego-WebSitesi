<template>
  <input 
    :type="type"  
    :placeholder="placeholder" 
    :value="modelValue"
    @input="$emit('update:modelValue', $event.target.value)"
    class="base-input"
  />
</template>

<script setup>
/* eslint-disable no-undef */
defineProps({
  modelValue: String,
  placeholder: {
    type: String,
    default: ''
  },
  type: {
    type: String,
    default: 'text'
  }
})

defineEmits(['update:modelValue'])
</script>

<style scoped>
.base-input {
  padding: 12px 16px;/*yazının kutu kenarlarına çarpmaması için boşluk */
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 14px;
  width: 100%;
  outline: none;
  transition: border-color 0.2s;
}

.base-input:focus {
  border-color: #FD8024; /*Kullanıcı inputa tıkladığında veya içine yazı yazarken devreye giren stil. */
}
</style>