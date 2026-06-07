<script setup>
defineProps({
  label: {
    type: String,
    required: true,
  },
})

defineEmits(['click'])
</script>

<template>
  <footer class="bottom-action">
    <button class="btn-primary" type="button" @click="$emit('click')">{{ label }}</button>
  </footer>
</template>

<style scoped>
.bottom-action {
  position: fixed;
  left: 50%;
  bottom: 0;
  transform: translateX(-50%);
  width: min(100%, 414px);
  background: #fff;
  border-top: 1px solid #e7e7e7;
  padding: 0.7rem 0.9rem calc(0.7rem + env(safe-area-inset-bottom));
}

.btn-primary {
  width: 100%;
  border: none;
  border-radius: 10px;
  font-size: 0.95rem;
  font-weight: 700;
  cursor: pointer;
  background: #0d4d3d;
  color: #fff;
  padding: 0.84rem;
}
</style>