<template>
  <div class="footer-column">
    <h4 class="column-title">{{ title }}</h4>
    <ul class="link-list">
      <li v-for="(link, index) in links" :key="index">
        <a href="#" class="footer-link">{{ link }}</a>
      </li>
    </ul>
  </div>
</template>

<script setup>
/* eslint-disable no-undef */
defineProps({
  title: {
    type: String,
    required: true
  },
  links: {
    type: Array,
    default: () => []
  }
})
</script>

<style scoped>
.footer-column {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.column-title {
  color: #fff;
  font-size: 14px;
  font-weight: bold;
  margin: 0;
  text-transform: uppercase;
}

.link-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.footer-link {
  color: #bdbdbd; /* Griye çalan beyaz */
  text-decoration: none;
  font-size: 13px;
  transition: color 0.2s;
}

.footer-link:hover {
  color: #fff;
  text-decoration: underline;
}
</style>