<template>
  <div class="dashboard-card">
    <div class="icon-circle">
      <img :src="icon" :alt="title" class="card-icon" />
    </div>
    <span class="card-title">{{ title }}</span>
  </div>
</template>

<script setup>
/* eslint-disable no-undef */
defineProps({
  title: String,
  icon: String
})
</script>

<style scoped>
.dashboard-card {
  background: #fff;
  border: 1px solid #eee;
  border-radius: 6px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 30px 20px;
  cursor: pointer;
  transition: box-shadow 0.2s, transform 0.2s;
  height: 100px; /* Kutuların yüksekliği */
  width: 180px;
}

.dashboard-card:hover {
  box-shadow: 0 4px 12px rgba(0,0,0,0.05);
  transform: translateY(-2px);
}

.icon-circle {
  width: 50px;
  height: 50px;
  background: #E4E4E4;
  border-radius: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 15px;
}

.card-icon {
  width: 24px;
  height: 24px;
  object-fit: contain;
}

.card-title {
  font-size: 13px;
  font-weight: bold;
  color: #000;
  text-transform: uppercase;
  text-align: center;
}
</style>