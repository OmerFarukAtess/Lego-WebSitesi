<template>
  <div class="newsletter-form">
    <label class="form-label">DİJİTAL PAZARLAMA E-POSTALARINA ABONE OLUN</label>
    
    <div class="input-group">
      <BaseInput 
        v-model="email" 
        placeholder="E-posta adresinizi giriniz" 
        class="news-input"
      />
      <button class="submit-btn"> › </button>
    </div>

    <div class="checkbox-group">
      <input type="checkbox" id="kvkk" v-model="agreed" />
      <label for="kvkk">
        <a href="#" class="kvkk-link">KVKK Sözleşmesi'ni</a> okudum, kabul ediyorum.
      </label>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import BaseInput from '@/components/atoms/BaseInput.vue'

const email = ref('')
const agreed = ref(false)
</script>

<style scoped>
.newsletter-form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-width: 400px;
}

.form-label {
  color: #fff;
  font-weight: bold;
  font-size: 12px;
  letter-spacing: 0.5px;
}

.input-group {
  display: flex;
  align-items: center;
}

:deep(.news-input) {
  border-top-right-radius: 0;
  border-bottom-right-radius: 0;
  height: 45px; 
}

.submit-btn {
  height: 45px;
  width: 50px;
  background-color: #FD8024;
  border: none;
  color: white;
  font-size: 24px;
  font-weight: bold;
  border-top-right-radius: 4px;
  border-bottom-right-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
}

.checkbox-group {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #fff;
  font-size: 11px;
}

.kvkk-link {
  color: #fff;
  text-decoration: underline;
  font-weight: bold;
}
</style>