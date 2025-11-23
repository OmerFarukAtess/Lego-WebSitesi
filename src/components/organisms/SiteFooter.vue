<template>
  <footer class="site-footer">
    <div class="footer-container">
      
      <div class="footer-top">
        <div class="brand-col">
          <img :src="logoImg" alt="Lego" class="footer-logo" />
        </div>

        <div class="links-col" v-for="(group, index) in linkGroups" :key="index">
          <h4 class="col-title">{{ group.title }}</h4>
          <ul>
            <li v-for="link in group.links" :key="link">{{ link }}</li>
          </ul>
        </div>

        <div class="store-col">
          <h4 class="col-title">MAĞAZALARIMIZ</h4>
          <BaseButton variant="primary" class="store-btn">
            <template #default>Mağazaları Listele</template>
          </BaseButton>
        </div>
      </div>

      <div class="footer-middle">
        <NewsletterForm />
        
        <div class="social-area">
          <span class="follow-text">BİZİ TAKİP EDİN</span>
          <div class="social-icons">
             <button class="icon-btn">
               <img :src="instaLogoImg" alt="Instagram" class="social-icon-img" />
             </button>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <p>
          Poreasji Brands Oyuncak Perakende Tic. Ltd. Şti. LEGO Group'un Türkiye'deki resmi lisanslı web sitesi partneridir. 
          Çevrimiçi ürün satın alabilmek için en az 18 yaşında olmalısınız. LEGO, LEGO logosu, Minifigure, DUPLO, 
          LEGENDS OF CHIMA, NINJAGO, BIONICLE, MINDSTORMS ve MIXELS LEGO Group'un ticari markalarıdır. 
          ©2025 The LEGO Group. Tüm hakları saklıdır.
        </p>
      </div>

    </div>
  </footer>
</template>

<script setup>
import NewsletterForm from '@/components/molecules/NewsletterForm.vue'
import BaseButton from '@/components/atoms/BaseButton.vue'

// Görseller
import logoImg from '@/assets/lego-logo.png' 
import instaLogoImg from '@/assets/insta-logo.png'

const linkGroups = [
  {
    title: 'Hakkımızda',
    links: ['LEGO Group Hakkında', 'LEGO.tr Hakkında', 'Sürdürülebilirlik']
  },
  {
    title: 'Destek',
    links: ['Bize Ulaşın', 'Teslimat Koşulları', 'Ödeme Seçenekleri', 'Gizlilik Sözleşmesi', 'Yapım Kılavuzu Bul', 'Yedek Parçalar']
  },
  {
    title: 'Hızlı Erişim',
    links: ['Anasayfa', 'Yeni Ürünler', 'İndirimdekiler', 'Sipariş Takip']
  }
]
</script>

<style scoped>
.site-footer {
  background-color: #251D4A;
  color: #fff;
  font-size: 13px;
  width: 100%;
}

/* İçerik Kapsayıcısı: İçeriği ortalar ve max genişlik verir */
.footer-container {
  max-width: 1200px; /* İçerik çok yayılmasın */
  margin: 0 auto; /* Ortala */
  padding: 40px;
}

.footer-top {
  display: flex;
  justify-content: flex-start; /* Sola yaslı başlasın */
  flex-wrap: wrap;
  gap: 135px; 
  margin-bottom: 40px;
}

.footer-logo {
  height: 50px;
  width: auto;
  display: block;
}

.col-title {
  font-weight: bold;
  margin-bottom: 15px;
  font-size: 14px;
}

.links-col ul {
  list-style: none;
  padding: 0;
}

.links-col li {
  margin-bottom: 8px;
  cursor: pointer;
  color: #ccc;
  transition: color 0.2s;
}

.links-col li:hover {
  color: #fff;
}

.store-col {
  /* Mağaza butonu sütunu en sağa gitmesin */
  min-width: 200px;
}

.store-btn {
  background-color: #FD8024 !important;
  border: none;
  color: #fff !important;
  width: 100%;
}

.footer-middle {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  border-bottom: 1px solid #3e3465;
  padding-bottom: 30px;
  margin-bottom: 20px;
  flex-wrap: wrap;
  gap: 20px;
}

.follow-text {
  font-weight: bold;
  display: block;
  margin-bottom: 10px;
}

.social-icons {
  display: flex;
  gap: 10px;
}

.icon-btn {
  background: none;
  border: none;
  padding: 0;
  cursor: pointer;
}

.social-icon-img {
  width: 30px;
  height: 30px;
  object-fit: contain;
}

.footer-bottom p {
  color: #ccc;
  font-size: 10px;
  line-height: 1.4;
  max-width: 100%;
}
</style>