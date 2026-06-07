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
  <section class="related-block">
    <div class="section-title">
      <h2>{{ title }}</h2>
    </div>
    <div class="related-grid">
      <article v-for="item in items" :key="item.name" class="item-card">
        <div class="thumb"></div>
        <p>{{ item.name }}</p>
        <span>{{ item.price }}</span>
      </article>
    </div>
  </section>
</template>

<style scoped>
.related-block {
  background: #fff;
  padding: 0.95rem 1rem;
  border-bottom: 1px solid #e7e7e7;
}

.section-title {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.related-grid {
  margin-top: 0.2rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.8rem;
}

.item-card {
  border: 1px solid #e7e7e7;
  border-radius: 9px;
  padding: 0.55rem;
}

.thumb {
  height: 86px;
  border-radius: 7px;
  background: linear-gradient(160deg, #f3f3f3 0%, #e8efe8 100%);
}

.item-card p {
  margin: 0.45rem 0 0.18rem;
  font-size: 0.82rem;
}

.item-card span {
  font-size: 0.84rem;
  font-weight: 800;
}

h2 {
  margin: 0 0 0.55rem;
  font-size: 1rem;
}
</style>