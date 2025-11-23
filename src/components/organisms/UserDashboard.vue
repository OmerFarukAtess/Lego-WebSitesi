<template>
  <div class="dashboard-container">
    <DashboardSidebar />

    <div class="dashboard-content">
      
      <div class="top-section">
        
        <div class="tracking-wrapper">
          <OrderTrackingBox class="custom-tracking-box" />
        </div>

        <div class="top-cards">
          <DashboardCard title="SİPARİŞLERİM" :icon="cartIcon" />
          <DashboardCard title="FAVORİLERİM" :icon="favIcon" />
          <DashboardCard title="HEDİYE ÇEKLERİM" :icon="giftIcon" />
        </div>
      </div>

      <div class="bottom-section">
        <DashboardCard title="ADRESLERİM" :icon="locIcon" />
        <DashboardCard title="STOK ALARM LİSTEM" :icon="stockIcon" />
      </div>

    </div>
  </div>
</template>

<script setup>
import DashboardSidebar from '@/components/molecules/DashboardSidebar.vue'
import OrderTrackingBox from '@/components/molecules/OrderTrackingBox.vue'
import DashboardCard from '@/components/molecules/DashboardCard.vue'

// İkonları import ediyoruz
import cartIcon from '@/assets/shoppingcart-icon.png'
import favIcon from '@/assets/favorite-icon.png'
import giftIcon from '@/assets/gift-icon.png'
import locIcon from '@/assets/location-icon.png'
import stockIcon from '@/assets/piece.png'
</script>

<style scoped>
.dashboard-container {
  display: flex;
  gap: 30px;
  max-width: 1200px;
  margin: 40px auto;
  padding: 0 20px;
  font-family: sans-serif;
  align-items: flex-start;
}

.dashboard-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

/* --- ÜST BÖLÜM --- */
.top-section {
  display: flex;
  gap: 20px;
  align-items: stretch; /* Yükseklikleri eşitlemeye çalışır */
}

/* Takip Kutusu Alanı */
.tracking-wrapper {
  flex: 1.2; /* Biraz daha geniş yer kaplasın */
  min-width: 300px;
}

/* OrderTrackingBox içindeki margin'i sıfırlamak için deep selector */
:deep(.custom-tracking-box) {
  margin-bottom: 0;
  height: 100%; 
  display: flex;
  flex-direction: column;
  justify-content: center;
}

/* Sağdaki 3 Kart Grubu */
.top-cards {
  flex: 1.8; /* Kalan alanı paylaşsınlar */
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 Eşit kolon */
  gap: 20px;
}

/* --- ALT BÖLÜM --- */
.bottom-section {
  display: flex;
  gap: 20px;
}

.bottom-section > * {
  width: calc((100% - 20px * 4) / 5 * 1.5); 
  min-width: 200px;
  flex: 0 0 auto; 
}


@media (max-width: 1100px) {
  .top-section {
    flex-direction: column;
  }
  .top-cards {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 768px) {
  .dashboard-container {
    flex-direction: column;
  }
  .top-cards {
    grid-template-columns: 1fr; 
  }
  .bottom-section {
    flex-wrap: wrap;
  }
  .bottom-section > * {
    width: 100%;
  }
}
</style>