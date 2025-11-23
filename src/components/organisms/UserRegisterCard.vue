<template>
  <div class="register-card">
    <div class="tabs">
      <div class="tab active">ÜYE KAYIT</div>
      <div class="tab inactive">ÜYE GİRİŞİ</div>
    </div>

    <form class="register-form" @submit.prevent>
      
      <div class="form-group">
        <BaseInput v-model="form.name" placeholder="Ad *" />
      </div>

      <div class="form-group">
        <BaseInput v-model="form.surname" placeholder="Soyad *" />
      </div>

      <div class="form-group">
        <BaseInput v-model="form.tc" placeholder="T.C. Kimlik No" maxlength="11" />
      </div>

      <div class="form-group">
        <BaseInput v-model="form.birthDate" placeholder="Doğum Tarihi" type="date" />
      </div>

      <div class="form-group">
        <PhoneInput v-model="form.phone" placeholder="Cep Telefonu *" />
      </div>

      <div class="form-group">
        <BaseInput v-model="form.email" placeholder="E-posta Adresi *" type="email" />
      </div>

      <div class="form-group">
        <BaseSelect v-model="form.city" placeholder="İl Seçiniz">
          <option 
            v-for="il in iller" 
            :key="il.value" 
            :value="il.value"
          >
            {{ il.text }}
          </option>
        </BaseSelect>
      </div>

      <div class="form-group">
        <BaseInput v-model="form.district" placeholder="İlçe" />
      </div>

      <div class="form-group">
        <PasswordInput v-model="form.password" placeholder="Şifre *" />
      </div>

      <div class="form-group">
        <PasswordInput v-model="form.passwordConfirm" placeholder="Şifre Tekrar *" />
      </div>

      <div class="agreements">
        <label class="checkbox-row">
          <input type="checkbox" v-model="form.agreeCommunication" />
          <span class="text">
            Ticari elektronik ileti, <b>e-posta</b>, <b>WhatsApp mesajı</b>, <b>SMS</b> ve <b>arama</b> metnini okudum, onaylıyorum. Tarafınızdan gönderilecek bilgilendirmeleri almak istiyorum.
          </span>
        </label>

        <label class="checkbox-row">
          <input type="checkbox" v-model="form.agreeMembership" />
          <span class="text">
            <b>Üyelik Sözleşmesi'ni</b> okudum ve kabul ediyorum.
          </span>
        </label>

        <label class="checkbox-row">
          <input type="checkbox" v-model="form.agreeKvkk" />
          <span class="text">
            <b>KVKK Sözleşmesi'ni</b> okudum ve kabul ediyorum.
          </span>
        </label>
      </div>

      <BaseButton variant="primary" class="submit-btn">KAYIT OL</BaseButton>

    </form>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import BaseInput from '@/components/atoms/BaseInput.vue'
import BaseButton from '@/components/atoms/BaseButton.vue'
import BaseSelect from '@/components/atoms/BaseSelect.vue'
import PasswordInput from '@/components/molecules/PasswordInput.vue'
import PhoneInput from '@/components/molecules/PhoneInput.vue'

// --- İller verisini import ediyoruz ---
import { iller } from '@/data/iller.js'

const form = reactive({
  name: '',
  surname: '',
  tc: '',
  birthDate: '',
  phone: '',
  email: '',
  city: '', 
  district: '',
  password: '',
  passwordConfirm: '',
  agreeCommunication: false,
  agreeMembership: false,
  agreeKvkk: false
})
</script>

<style scoped>

.register-card {
  width: 100%;
  max-width: 500px;
  background: #fff;
  padding: 20px;
  font-family: sans-serif;
}
.tabs {
  display: flex;
  gap: 20px;
  border-bottom: 1px solid #eee;
  margin-bottom: 20px;
}
.tab {
  font-weight: bold;
  font-size: 14px;
  padding-bottom: 10px;
  cursor: pointer;
}
.tab.active {
  color: #E35205;
  border-bottom: 3px solid #E35205;
}
.tab.inactive { color: #000; }
.register-form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}
.agreements {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin: 10px 0;
}
.checkbox-row {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 12px;
  color: #333;
  cursor: pointer;
}
.checkbox-row input { margin-top: 3px; }
.text b {
  font-weight: bold;
  text-decoration: underline;
}
.submit-btn {
  width: 100%;
  background-color: #F37021 !important;
  color: #fff !important;
  justify-content: center;
  padding: 14px;
  font-size: 16px;
  margin-top: 10px;
}
</style>