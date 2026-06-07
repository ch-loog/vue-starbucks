<script setup>
defineProps({
  visible: {
    type: Boolean,
    default: false,
  },
})

defineEmits(['close', 'complete'])
</script>

<template>
  <section v-show="visible" class="overlay" aria-hidden="false" @click.self="$emit('close')">
    <div class="success-panel" aria-live="polite">
      <h2>領取成功</h2>
      <p>你已成功領取「大杯飲品買一送一」電子票券。</p>
      <p class="voucher-code">票券代碼：SBX-APR26-8821</p>
      <button class="btn-secondary" type="button" @click="$emit('complete')">完成</button>
    </div>
  </section>
</template>

<style scoped>
.overlay {
  position: fixed;
  inset: 0;
  z-index: 30;
  background: rgba(0, 0, 0, 0.44);
  display: grid;
  place-items: end center;
  padding: 1rem;
}

.success-panel {
  width: min(100%, 414px);
  background: #fff;
  border-radius: 18px;
  padding: 1rem;
  animation: slideUp 0.28s ease-out;
}

.success-panel p {
  margin: 0 0 0.8rem;
  color: #4c4c4c;
  font-size: 0.88rem;
  line-height: 1.55;
}

.voucher-code {
  font-weight: 900;
  color: #0d4d3d;
}

.btn-secondary {
  border: none;
  border-radius: 10px;
  background: #ececec;
  color: #4a4a4a;
  padding: 0.72rem;
  font-size: 0.95rem;
  font-weight: 700;
  cursor: pointer;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(18px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>