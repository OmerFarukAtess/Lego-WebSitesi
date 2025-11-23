<template>
  <div class="app-container">
    <aside class="sidebar">
      <div class="sidebar-header">
        <h3>LEGO Sayfa Yapısı</h3>
        <p class="subtitle">Organisms Only</p>
      </div>
      
      <div class="list-container">
        <ul>
          <li 
            v-for="(comp, name) in componentsList" 
            :key="name" 
            @click="activeComponent = name"
            :class="{ active: activeComponent === name }"
          >
            {{ name }}
          </li>
        </ul>
      </div>
    </aside>

    <main class="preview-area">
      <header class="preview-header">
        <h2>{{ activeComponent || 'Görüntülemek için bir bölüm seçin' }}</h2>
      </header>
      
      <div v-if="activeComponent" class="component-wrapper">
        <component :is="componentsList[activeComponent]" />
      </div>
      
      <div v-else class="empty-state">
        <p>👈 Soldan bir ana blok (Organizma) seçin.</p>
      </div>
    </main>
  </div>
</template>

<script setup>
import { shallowRef, ref } from 'vue'

// --- SADECE ORGANİZMALAR IMPORT EDİLİYOR ---
import SiteHeader from '@/components/organisms/SiteHeader.vue'
import SiteFooter from '@/components/organisms/SiteFooter.vue'
import HomeCampaign from '@/components/organisms/HomeHero.vue'
import CategoryCarousel from '@/components/organisms/CategoryCarousel.vue'
import ProductSlider from '@/components/organisms/ProductSlider.vue'
import ProductDetail from '@/components/organisms/ProductDetail.vue'
import ShoppingCart from '@/components/organisms/ShoppingCart.vue'
import UserLoginCard from '@/components/organisms/UserLoginCard.vue'
import UserRegisterCard from '@/components/organisms/UserRegisterCard.vue'
import UserDashboard from '@/components/organisms/UserDashboard.vue'

// Listede sadece Organizmalar var
const componentsList = shallowRef({
  // Genel Yapı
  'Site Header': SiteHeader,
  'Site Footer': SiteFooter,
  
  // Ana Sayfa Parçaları
  'Home: Home Campaign': HomeCampaign,
  'Home: Category Carousel': CategoryCarousel,
  'Home: Product Slider': ProductSlider,

  // Ürün & Sepet Sayfaları
  'Page: Product Detail': ProductDetail,
  'Page: Shopping Cart': ShoppingCart,

  // Kullanıcı İşlemleri
  'User: Login Card': UserLoginCard,
  'User: Register Form': UserRegisterCard,
  'User: Dashboard': UserDashboard
})

const activeComponent = ref(null)
</script>

<style>
/* Global Reset & Font */
* { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif; }

.app-container { display: flex; height: 100vh; width: 100vw; overflow: hidden; }

/* Sidebar */
.sidebar {
  width: 260px;
  background: #2c3e50;
  color: #ecf0f1;
  display: flex;
  flex-direction: column;
  border-right: 1px solid #1a252f;
  flex-shrink: 0;
}

.sidebar-header {
  padding: 20px;
  background-color: #1a252f;
  border-bottom: 1px solid #34495e;
}

.subtitle {
  font-size: 12px;
  color: #95a5a6;
  margin-top: 5px;
}

.list-container {
  flex: 1;
  overflow-y: auto;
  padding: 10px;
}

.sidebar ul { list-style: none; }

.sidebar li {
  padding: 15px;
  cursor: pointer;
  border-radius: 4px;
  margin-bottom: 5px;
  font-size: 14px;
  transition: all 0.2s ease;
  border-left: 4px solid transparent;
}

.sidebar li:hover { background: #34495e; }

.sidebar li.active {
  background: #27ae60;
  color: white;
  border-left-color: #2ecc71;
  font-weight: bold;
}

/* Önizleme Alanı */
.preview-area {
  flex: 1;
  background: white;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.preview-header {
  padding: 15px 30px;
  background: white;
  border-bottom: 1px solid #ddd;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}

.component-wrapper {
  flex: 1;
  padding: 40px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  align-items: center; 
}

/* Organizmaların tam genişlikte görünmesi için */
.component-wrapper > * {
  max-width: 100%; 
  width: 100%; 
}

.empty-state {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #7f8c8d;
  font-size: 18px;
}
</style>