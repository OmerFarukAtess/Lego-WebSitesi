<template>
  <div class="summary-card">
    <h3 class="summary-title">Sipariş Özeti</h3>

    <div class="discount-row">
      <input type="text" placeholder="İndirim Kodu" class="discount-input" />
      <button class="apply-btn">Uygula</button>
    </div>

    <div class="calc-rows">
      <div class="row">
        <span>Sipariş değeri (1) Ürün</span>
        <span>{{ formatPrice(totalPrice) }} TL</span>
      </div>
      
      <div class="free-shipping-msg">
        Tebrikler ÜCRETSİZ teslimat için hak kazandınız
      </div>
    </div>

    <div class="total-row">
      <span class="total-label">Sipariş Toplamı</span>
      <span class="total-amount">{{ formatPrice(totalPrice) }} TL</span>
    </div>
    <div class="tax-info">
      {{ formatPrice(kdv) }} TL KDV Dahil
    </div>

    <BaseButton variant="primary" class="checkout-btn">
      Satın Al
    </BaseButton>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import BaseButton from '@/components/atoms/BaseButton.vue'

/* eslint-disable no-undef */
const props = defineProps({
  totalPrice: {
    type: Number,
    required: true
  }
})

// KDV Hesaplama (Örnek: %18 varsayımı ile içerikteki vergi)
// Mat: Tutar / 1.20 * 0.20 (Eğer %20 ise) 
const kdv = computed(() => (props.totalPrice * 0.166).toFixed(2))

const formatPrice = (value) => {
  return Number(value).toLocaleString('tr-TR', { minimumFractionDigits: 2 })
}
</script>

<style scoped>
.summary-card {
  background: #fff;
  padding: 20px;

}

.summary-title {
  font-size: 18px;
  font-weight: bold;
  margin-bottom: 20px;
}

.discount-row {
  display: flex;
  margin-bottom: 25px;
}

.discount-input {
  flex: 1;
  padding: 10px;
  border: 1px solid #ccc;
  border-right: none;
  border-radius: 4px 0 0 4px;
  outline: none;
}

.apply-btn {
  padding: 10px 20px;
  background: #e0e0e0;
  border: 1px solid #ccc;
  border-left: none;
  border-radius: 0 4px 4px 0;
  font-weight: bold;
  cursor: pointer;
  color: #333;
}

.calc-rows {
  margin-bottom: 20px;
  font-size: 14px;
}

.row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  color: #333;
}

.free-shipping-msg {
  color: #008535; 
  font-size: 13px;
  margin-top: 5px;
}

.total-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: bold;
  font-size: 18px;
  margin-bottom: 5px;
  padding-top: 15px;
  border-top: 1px solid #eee;
}

.tax-info {
  font-size: 12px;
  color: #666;
  text-align: left; 
  margin-bottom: 20px;
}

.checkout-btn {
  width: 100%;
  justify-content: center;
  background-color: #FD8024 !important; 
  color: #fff !important;
  height: 50px;
  font-size: 16px;
  border-radius: 25px !important;
}
</style>