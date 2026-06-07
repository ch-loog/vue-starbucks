<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },
  subtitle: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <section class="promo-banner" aria-label="活動加碼">
    <strong>{{ title }}</strong>
    <span>{{ subtitle }}</span>
  </section>
</template>

<style scoped>
.promo-banner {
  margin: 0.75rem 0;
  background: linear-gradient(100deg, #ffb8cc 0%, #ffa8b8 100%);
  color: #5f1e37;
  padding: 0.75rem 1rem;
  display: grid;
  gap: 0.2rem;
  font-size: 0.92rem;
  border-top: 1px solid #ffc3d2;
  border-bottom: 1px solid #ffc3d2;
}
</style>