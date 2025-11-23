<template>
  <div class="login-drawer">
    <div class="drawer-header">
      <div class="header-left">
        <img :src="legoLogo" alt="Lego" class="header-logo" />
        <h2 class="header-title">Hesabım</h2>
      </div>
      <button class="close-btn">✕</button>
    </div>
    
    <div class="header-line"></div>

    <div class="tab-header">
      <span class="active-tab">Üye Girişi</span>
    </div>

    <form class="login-form" @submit.prevent>
      
      <div class="form-group">
        <label class="input-label">E-Posta</label>
        <p class="helper-text">(LEGO.StoreTurkey.com.tr hesabınızı kullanabilirsiniz)</p>
        <BaseInput 
          v-model="email" 
          placeholder="E-posta adresinizi giriniz"
          class="custom-input"
        />
      </div>

      <div class="form-group">
        <label class="input-label">Şifre</label>
        <PasswordInput 
          v-model="password" 
          placeholder="Şifrenizi giriniz" 
        />
      </div>

      <div class="form-actions">
        <label class="checkbox-container">
          <input type="checkbox" v-model="rememberMe" />
          <span class="checkmark"></span>
          <span class="cb-label">Beni Hatırla</span>
        </label>
        
        <a href="#" class="forgot-link">Şifremi Unuttum</a>
      </div>

      <div class="button-group">
        <button class="action-btn btn-orange">Oturum Aç</button>
        
        <button class="action-btn btn-dark">Kayıt Ol</button>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import BaseInput from '@/components/atoms/BaseInput.vue'
import PasswordInput from '@/components/molecules/PasswordInput.vue'
import legoLogo from '@/assets/OturumAcLogo.jpg' 

const email = ref('')
const password = ref('')
const rememberMe = ref(true)
</script>

<style scoped>
.login-drawer {
  background: #fff;
  width: 100%;
  max-width: 400px;
  font-family: sans-serif;
  border: 1px solid #eee; /* Önizlemede belli olsun diye */
  padding-bottom: 20px;
}

/* HEADER */
.drawer-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 10px;
}

.header-logo {
  width: 30px;
  height: 30px;
  object-fit: contain;
}

.header-title {
  font-size: 18px;
  font-weight: bold;
  color: #000;
}

.close-btn {
  background: none;
  border: none;
  font-size: 24px;
  font-weight: bold;
  cursor: pointer;
}

/* SARI ÇİZGİ */
.header-line {
  height: 2px;
  background-color: #FFCF00; 
  width: 100%;
}

/* SEKME */
.tab-header {
  padding: 0 20px;
  margin-top: 20px;
  border-bottom: 1px solid #ccc;
}

.active-tab {
  display: inline-block;
  font-weight: bold;
  color: #E35205; 
  border-bottom: 3px solid #E35205;
  padding-bottom: 10px;
  font-size: 14px;
}

/* FORM */
.login-form {
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.input-label {
  font-weight: bold;
  font-size: 13px;
  color: #000;
  margin-bottom: 4px;
}

.helper-text {
  font-size: 11px;
  color: #333;
  margin-bottom: 8px;
}

:deep(.custom-input) {
  height: 44px; 
}

/* AKSİYONLAR */
.form-actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 13px;
}

.checkbox-container {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  user-select: none;
}

/* Özel Checkbox Stili */
.checkbox-container input {
  position: absolute;
  opacity: 0;
  cursor: pointer;
  height: 0;
  width: 0;
}

.checkmark {
  height: 18px;
  width: 18px;
  border: 1px solid #E35205; 
  border-radius: 2px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.checkbox-container input:checked ~ .checkmark {
  background-color: #fff;
}

.checkbox-container input:checked ~ .checkmark:after {
  content: "✔";
  color: #E35205;
  font-size: 12px;
}

.cb-label {
  font-weight: bold;
}

.forgot-link {
  color: #000;
  text-decoration: none;
  font-size: 12px;
}

/* BUTON GRUBU */
.button-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 10px;
}

.action-btn {
  width: 100%;
  padding: 12px;
  font-weight: bold;
  font-size: 14px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.btn-orange {
  background-color: #F37021; 
  color: #fff;
}

.btn-dark {
  background-color: #1F1532; 
  color: #fff;
}
</style>