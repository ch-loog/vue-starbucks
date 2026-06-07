<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },
  items: {
    type: Array,
    required: true,
  },
})
</script>

<template>
  <section class="detail-block">
    <h2>{{ title }}</h2>
    <p v-for="item in items" :key="item">{{ item }}</p>
  </section>
</template>

<style scoped>
.detail-block {
  background: #fff;
  padding: 0.95rem 1rem;
  border-bottom: 1px solid #e7e7e7;
}

.detail-block p {
  margin: 0 0 0.45rem;
  font-size: 0.88rem;
  color: #444;
  line-height: 1.55;
}

h2 {
  margin: 0 0 0.55rem;
  font-size: 1rem;
}
</style>