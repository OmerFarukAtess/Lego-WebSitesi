<template>
  <header class="site-header">
    <TopBar />
    <NavBar />
  </header>
</template>

<script setup>
import TopBar from '@/components/molecules/TopBar.vue'
import NavBar from '@/components/molecules/NavBar.vue'
</script>

<style scoped>
.site-header {
  display: flex;
  flex-direction: column;
  width: 100%;
}
</style>