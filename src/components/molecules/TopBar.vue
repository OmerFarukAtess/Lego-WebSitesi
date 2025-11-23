<template>
  <div class="top-bar">
    <div class="left">
      <BaseButton variant="primary" icon="←" class="rounded-btn">OYUN ALANI</BaseButton>
    </div>
    
    <div class="center">
      <button class="nav-arrow" @click="prevMessage">‹</button>
      
      <div class="carousel-container">
        <Transition :name="transitionDirection">
          <span :key="currentIndex" class="promo-text">
            {{ messages[currentIndex] }}
          </span>
        </Transition>
      </div>
      
      <button class="nav-arrow" @click="nextMessage">›</button>
    </div>

    <div class="right">
      <a href="#" class="login-link">
        <img :src="loginIcon" alt="User" class="login-icon" />
        Oturum Aç
      </a>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import BaseButton from '@/components/atoms/BaseButton.vue'
import loginIcon from '@/assets/OturumAcLogo.jpg'

const messages = [
  "3500 TL ve üzeri alışverişlerinizde ücretsiz kargo",
  "Seçili Lego Setlerinde Büyük Fırsatlar"
]

const currentIndex = ref(0)
// Animasyon yönünü tutacak reaktif değişken (Varsayılan sağa kayma)
const transitionDirection = ref('slide-right')

const nextMessage = () => {
  // Önce yönü belirle
  transitionDirection.value = 'slide-right'
  
  // Sonra index'i değiştir (Vue bu değişikliği algılayıp animasyonu başlatacak)
  if (currentIndex.value < messages.length - 1) {
    currentIndex.value++
  } else {
    currentIndex.value = 0
  }
}

const prevMessage = () => {
  // Önce yönü belirle
  transitionDirection.value = 'slide-left'

  if (currentIndex.value > 0) {
    currentIndex.value--
  } else {
    currentIndex.value = messages.length - 1
  }
}
</script>

<style scoped>
.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 40px; /* Paddingi biraz kıstık çünkü içeride yükseklik ayarı yapıcaz */
  background-color: #fff;
  height: 30px;
  overflow: hidden; /* Taşan animasyonlar görünmesin */
  margin-bottom: 5px;
}

.left {
  width: 200px;
  align-items: center;
}

.center {
  font-size: 13px;
  font-weight: 500;
  display: flex;
  align-items: center;
  user-select: none;
  gap: 10px;
}

/* Animasyonun gerçekleşeceği çerçeve */
.carousel-container {
  position: relative;
  width: 350px; /* Sabit bir genişlik şart */
  height: 50px; /* Topbar yüksekliği kadar */
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden; /* Yazılar kayarken dışarı taşmasın */
}

.nav-arrow {
  background: none;
  border: none;
  font-size: 20px;
  cursor: pointer;
  padding: 0 200px;
  font-weight: bold;
  z-index: 2; /* Oklar yazının üstünde kalsın */
}

.promo-text {
  text-align: center;
  width: 100%;
  white-space: nowrap; /* Yazı tek satırda kalsın */
}

.login-link {
  text-decoration: none;
  color: #000;
  font-weight: bold;
  font-size: 13px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.login-icon {
  width: 20px;
  height: 20px;
  object-fit: contain;
  border-radius: 2px;
}

/* --- ANİMASYON CSS --- */

/* Animasyon sırasındaki ortak kurallar.
 position: absolute; sayesinde eski ve yeni yazı üst üste biner.
*/
.slide-right-enter-active,
.slide-right-leave-active,
.slide-left-enter-active,
.slide-left-leave-active {
  transition: all 0.4s ease-in-out; /* Hız ve yumuşaklık ayarı */
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%); /* Tam merkeze hizalama */
  width: 100%;
}

/* === SAĞA KAYDIRMA (Sağ oka basınca) === */
/* Yeni gelen (Sağdan girer) */
.slide-right-enter-from {
  transform: translate(100%, -50%); /* X ekseninde %100 sağda başla */
  opacity: 0;
}
/* Eski giden (Sola çıkar) */
.slide-right-leave-to {
  transform: translate(-150%, -50%); /* X ekseninde %150 sola git */
  opacity: 0;
}

/* === SOLA KAYDIRMA (Sol oka basınca) === */
/* Yeni gelen (Soldan girer) */
.slide-left-enter-from {
  transform: translate(-150%, -50%); /* X ekseninde %150 solda başla */
  opacity: 0;
}
/* Eski giden (Sağa çıkar) */
.slide-left-leave-to {
  transform: translate(100%, -50%); /* X ekseninde %100 sağa git */
  opacity: 0;
}

:deep(.rounded-btn) {
  border-radius: 10px !important; /* Köşeleri kıvırır. Değeri artırırsan daha yuvarlak olur */
}
</style>