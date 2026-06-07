<script setup>
defineProps({
  brand: {
    type: String,
    required: true,
  },
  title: {
    type: String,
    required: true,
  },
  price: {
    type: String,
    required: true,
  },
  point: {
    type: String,
    required: true,
  },
})
</script>

<template>
  <section class="product-summary">
    <p class="brand">{{ brand }}</p>
    <h1 id="product-title">{{ title }}</h1>
    <p class="price">{{ price }}</p>
    <p class="point">{{ point }}</p>
  </section>
</template>

<style scoped>
.product-summary {
  background: #fff;
  padding: 0.95rem 1rem;
  border-bottom: 1px solid #e7e7e7;
}

.brand {
  margin: 0;
  font-size: 0.82rem;
  color: #6f6f6f;
}

h1 {
  margin: 0.35rem 0 0.55rem;
  font-size: 1.1rem;
  line-height: 1.4;
}

.price {
  margin: 0;
  font-size: 1.2rem;
  font-weight: 900;
}

.point {
  margin: 0.35rem 0 0;
  color: #2e8f4f;
  font-size: 0.82rem;
}
</style>