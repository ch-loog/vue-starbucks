<script setup>
defineProps({
  visible: {
    type: Boolean,
    default: false,
  },
  cardNumber: {
    type: String,
    default: '',
  },
  errorMessage: {
    type: String,
    default: '',
  },
})

defineEmits(['close', 'submit', 'update:cardNumber'])
</script>

<template>
  <section v-show="visible" class="overlay" aria-hidden="false" @click.self="$emit('close')">
    <div class="claim-panel" aria-labelledby="claim-title" role="dialog" aria-modal="true">
      <h2 id="claim-title">輸入會員卡號領取</h2>
      <p class="claim-hint">請輸入 16 碼星巴克會員卡號，完成中獎資格核對。</p>

      <form novalidate @submit.prevent="$emit('submit')">
        <label for="card-number">星巴克會員卡號</label>
        <input
          id="card-number"
          :value="cardNumber"
          inputmode="numeric"
          autocomplete="off"
          placeholder="例如：1234 5678 9012 3456"
          maxlength="19"
          required
          @input="$emit('update:cardNumber', $event.target.value)"
        />
        <p class="error-message" aria-live="polite">{{ errorMessage }}</p>

        <div class="form-actions">
          <button class="btn-secondary" type="button" @click="$emit('close')">取消</button>
          <button class="btn-primary" type="submit">確認領取</button>
        </div>
      </form>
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

.claim-panel {
  width: min(100%, 414px);
  background: #fff;
  border-radius: 18px;
  padding: 1rem;
  animation: slideUp 0.28s ease-out;
}

.claim-hint {
  margin: 0 0 0.8rem;
  color: #4c4c4c;
  font-size: 0.88rem;
  line-height: 1.55;
}

label {
  display: inline-block;
  margin-bottom: 0.4rem;
  font-weight: 700;
  font-size: 0.88rem;
}

input {
  width: 100%;
  border: 1px solid #d6d6d6;
  border-radius: 10px;
  padding: 0.74rem 0.82rem;
  font-size: 0.95rem;
}

input:focus {
  outline: none;
  border-color: #0d4d3d;
  box-shadow: 0 0 0 2px #f2f8f5;
}

.error-message {
  min-height: 1.2rem;
  margin: 0.35rem 0 0;
  color: #bf2f2f;
  font-size: 0.82rem;
}

.form-actions {
  margin-top: 0.4rem;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.55rem;
}

.btn-primary,
.btn-secondary {
  border: none;
  border-radius: 10px;
  font-size: 0.95rem;
  font-weight: 700;
  cursor: pointer;
}

.btn-primary {
  background: #0d4d3d;
  color: #fff;
  padding: 0.84rem;
}

.btn-secondary {
  background: #ececec;
  color: #4a4a4a;
  padding: 0.72rem;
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