<template>
  <div class="nav-wrapper">
    
    <nav class="nav-bar">
      <div class="nav-left">
        <div class="logo-container">
          <img :src="logoImg" alt="Lego Logo" class="logo-img" />
        </div>

        <ul class="menu">
          <li 
            @click="toggleMenu('products')"  
            :class="{ active: activeMenu === 'products' }"
          >
            ÜRÜNLER
            <span class="underline" v-if="activeMenu === 'products'"></span>
          </li>
          
          <li 
            @click="toggleMenu('discovery')" 
            :class="{ active: activeMenu === 'discovery' }"
          >
            KEŞİF
            <span class="underline" v-if="activeMenu === 'discovery'"></span>
          </li>
          
          <li 
            @click="toggleMenu('help')" 
            :class="{ active: activeMenu === 'help' }"
          >
            YARDIM
            <span class="underline" v-if="activeMenu === 'help'"></span>
          </li>
        </ul>
        
        <BaseButton variant="secondary" class="new-btn">YENİLER</BaseButton>
      </div>

      <div class="nav-right">
        <button class="icon-btn" @click="toggleSearch">
          <img :src="searchImg" alt="Ara" />
        </button>
        
        <button class="icon-btn">
          <img :src="favImg" alt="Favoriler" />
        </button>
        
        <button class="icon-btn cart-btn">
          <img :src="bagImg" alt="Sepet" />
          <span class="cart-count">(0)</span>
        </button>
      </div>

      <NavMenuOverlay 
        :isOpen="!!activeMenu"   
        :links="currentLinks"
        @close="closeMenu"
      />
    </nav>

    <div v-if="isSearchOpen" class="search-drawer">
      <div class="search-container">
        
        <BaseInput 
          v-model="searchQuery" 
          placeholder="Aradığınız ürün, kategori veya markayı yazınız."
          class="search-input-field"
        />
        
        <button class="search-submit-btn">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line></svg>
        </button>

      </div>
    </div>

  </div>
</template>

<script setup>
import { ref, computed } from 'vue' //vue 3 ün kendi araçlarını import eder
import BaseButton from '@/components/atoms/BaseButton.vue'
import BaseInput from '@/components/atoms/BaseInput.vue'
import NavMenuOverlay from '@/components/molecules/NavMenuOverlay.vue'

// Görseller
import logoImg from '@/assets/lego-logo.png'
import searchImg from '@/assets/search-icon.png'
import favImg from '@/assets/favorite-icon.png'
import bagImg from '@/assets/shoppingbag-icon.png'

// Menü Verileri
const menuData = {
  products: [
    { 
      id: 'themes', text: 'Temalara göre setler', subTitle: 'Tüm Temalara göre setler',
      children: ['LEGO® Animal Crossing™', 'Architecture', 'LEGO® Art', 'Batman™', 'City', 'Classic', 'Creator 3-in-1', 'DC', 'Disney™', 'LEGO® DUPLO®', 'Friends', 'Harry Potter™', 'LEGO® Icons', 'Ideas', 'Jurassic World', 'Marvel', 'Minecraft®', 'Minifigures', 'NINJAGO®', 'Star Wars™', 'Technic™'] 
    },
    { 
      id: 'ages', text: 'Yaşlar', subTitle: 'Tüm Yaşlar',
      children: ['1½-3 Yaş', '4-5 Yaş', '6-8 Yaş', '9-12 Yaş', '13-17 Yaş', '18+ Yaş']
    },
    { id: 'decor', text: 'LEGO® Dekoru' },
    { 
      id: 'interests', text: 'İlgi Alanları', subTitle: 'Tüm İlgi Alanları',
      children: ['Araçlar', 'Ejderhalar', 'Filmler', 'Formula 1®', 'Hayvanlar', 'Müzik', 'Prensesler', 'Uzay', 'Yapılar']
    },
    { id: 'exclusive', text: 'Sadece Burada' },
    { id: 'new', text: 'Yeni' },
    { id: 'sales', text: 'İndirimler ve Fırsatlar' }
  ],
  discovery: [
    { id: 'd1', text: 'Tüm LEGO Temaları' },
    { id: 'd2', text: 'Tüm LEGO İlgi Alanları' },
    { id: 'd3', text: 'Yetişkinlerin Dünyası' },
    { id: 'd4', text: 'Formula 1' },
    { id: 'd5', text: 'Her Zaman Doğru Hediye' }
  ],
  help: [
    { id: 'h1', text: 'Bize Ulaşın' },
    { id: 'h2', text: 'Mağazalarımız' },
    { id: 'h3', text: 'Teslimat Koşulları' },
    { id: 'h4', text: 'Yapım Kılavuzu Bul' },
    { id: 'h5', text: 'Yedek Parçalar' }
  ]
}

// State
const activeMenu = ref(null)// hangi menünün aktif olduğunu
const isSearchOpen = ref(false) // Arama kutusu durumu
const searchQuery = ref('')//arana input değeri

const currentLinks = computed(() => activeMenu.value ? menuData[activeMenu.value] : [])

// Fonksiyonlar
const toggleMenu = (menuName) => {
  // Menü açılırsa aramayı kapat
  isSearchOpen.value = false;
  if (activeMenu.value === menuName) activeMenu.value = null
  else activeMenu.value = menuName
}

const closeMenu = () => {
  activeMenu.value = null
}

const toggleSearch = () => {
  // Arama açılırsa menüyü kapat
  activeMenu.value = null
  isSearchOpen.value = !isSearchOpen.value
  // Kapanırsa inputu temizle
  if (!isSearchOpen.value) searchQuery.value = ''
}
</script>

<style scoped>
.nav-wrapper {
  width: 100%;
  position: relative;
  z-index: 50;/* navigasyonun her zaman diper içeriklerin üstünde görünmesini sağlar */
}


.nav-bar {/*navigasyon çubuğu stili */
  background-color: #FFCF00; 
  height: 70px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 250px;
  position: relative;
}

.nav-left {
  display: flex;
  align-items: center;
  gap: 30px;
  height: 100%;
}

.logo-container { display: flex; align-items: center; }
.logo-img { height: 50px; width: auto; display: block; }

.menu {/*bu menünün tüm özellikleri için */
  list-style: none;
  display: flex;
  gap: 25px;
  font-weight: bold;
  font-size: 14px;
  padding: 0;
  margin: 0;
  height: 100%;
}

.menu li {/*bu menüdeki her tekil öğe için */
  cursor: pointer;/*Tıklanabilir cursor gösterir */
  position: relative;
  display: flex;
  align-items: center;
  height: 100%;
  user-select: none;
}

.underline {
  position: absolute; bottom: 0; left: 0; width: 100%; height: 2px; background-color: #000;
}

.new-btn {/*Yeniler butonu için */
  background-color: #fff !important;
  color: #d01012 !important;
  border: none !important;
}

.nav-right { display: flex; gap: 20px; align-items: center; }

.icon-btn {
  background: none; border: none; cursor: pointer; padding: 0;
  display: flex; align-items: center; justify-content: center;
}
.icon-btn img { width: 20px; height: 20px; object-fit: contain; }

.cart-btn { display: flex; align-items: center; gap: 5px; font-weight: bold; font-size: 14px; }

/* --- ARAMA KUTUSU STİLLERİ --- */
.search-drawer {
  background-color: #fff;
  padding: 20px 0;
  width: 100%;
  box-shadow: 0 4px 10px rgba(0,0,0,0.05);
  border-bottom: 1px solid #eee;
  display: flex;
  justify-content: center;
}

@keyframes slideDownSearch {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}

.search-container {
  width: 700px;
  max-width: 90%;
  position: relative;
  display: flex;
  align-items: center;
}

/* BaseInput stilini ezme */
:deep(.search-input-field) {
  width: 100%;
  height: 50px;
  border-radius: 4px;
  border: 1px solid #ccc;
  padding-right: 50px; /* İkon için yer */
  font-size: 14px;
}

:deep(.search-input-field:focus) {
  border-color: #000;
}

.search-submit-btn {
  position: absolute;
  right: 10px;
  background: none;
  border: none;
  cursor: pointer;
  color: #000;
  display: flex;
  align-items: center;
  justify-content: center;
}

.search-submit-btn:hover {/*mouse üstüne gelince olan büyüme */
  transform: scale(1.1);
}
</style>