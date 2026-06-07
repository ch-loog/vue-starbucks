<script setup>
import { onBeforeUnmount, ref } from 'vue'

import AppHeader from './component/AppHeader.vue'
import BottomActionBar from './component/BottomActionBar.vue'
import ClaimDialog from './component/ClaimDialog.vue'
import DetailBlock from './component/DetailBlock.vue'
import HeroCard from './component/HeroCard.vue'
import ProductSummary from './component/ProductSummary.vue'
import PromoBanner from './component/PromoBanner.vue'
import RelatedGrid from './component/RelatedGrid.vue'
import SuccessDialog from './component/SuccessDialog.vue'

const openClaim = ref(false)
const showSuccess = ref(false)
const cardNumber = ref('')
const errorMessage = ref('')

const productDetails = [
  '商品內容：大杯那堤 1 杯與檸檬乳酪蛋糕 1 份。',
  '兌換期限：票券核發日後 30 日內有效，逾期失效不得補發。',
  '使用方式：至星巴克指定門市出示票券條碼，由門市夥伴協助核銷。',
  '注意事項：本票券不得折現、不得與其他優惠併用，實際供應依門市現場為準。',
]

const relatedProducts = [
  { name: '美式咖啡 4 杯組', price: 'NT$140' },
  { name: '那堤 2 杯組', price: 'NT$115' },
  { name: '起司蛋糕組合', price: 'NT$225' },
  { name: '冷萃咖啡組', price: 'NT$155' },
]

let jokeTimer = null

function normalizeCardNumber(value) {
  return value.replace(/\s+/g, '').replace(/[^0-9]/g, '')
}

function formatCardNumber(value) {
  return value.replace(/(.{4})/g, '$1 ').trim()
}

function validateCardNumber(value) {
  if (!/^\d{16}$/.test(value)) {
    return '卡號格式錯誤，請輸入 16 碼數字。'
  }

  if (/^(\d)\1{15}$/.test(value)) {
    return '卡號無效，請確認後再試一次。'
  }

  return ''
}

function openClaimPanel() {
  openClaim.value = true
  showSuccess.value = false
  errorMessage.value = ''
}

function closeClaimPanel() {
  openClaim.value = false
  errorMessage.value = ''
}

function handleCardInput(value) {
  const normalized = normalizeCardNumber(value).slice(0, 16)
  cardNumber.value = formatCardNumber(normalized)
}

function handleSubmit() {
  const normalizedCardNumber = normalizeCardNumber(cardNumber.value)
  const validationMessage = validateCardNumber(normalizedCardNumber)

  if (validationMessage) {
    errorMessage.value = validationMessage
    return
  }

  errorMessage.value = ''
  openClaim.value = false
  showSuccess.value = true

  window.clearTimeout(jokeTimer)
  jokeTimer = window.setTimeout(() => {
    window.alert('你被騙了')
  }, 120)
}

function closeSuccessPanel() {
  showSuccess.value = false
}

function resetFlow() {
  showSuccess.value = false
  openClaim.value = false
  cardNumber.value = ''
  errorMessage.value = ''
}

onBeforeUnmount(() => {
  window.clearTimeout(jokeTimer)
})
</script>

<template>
  <div class="mobile-shell">
    <AppHeader />

    <main>
      <HeroCard />

      <ProductSummary
        brand="星巴克"
        title="【星巴克】感謝有你組合"
        price="NT$175"
        point="LINE POINTS 回饋 4%"
      />

      <PromoBanner title="一起和莎莉狂歡生日派對" subtitle="天天精選 17% 驚喜回饋" />

      <DetailBlock title="商品資訊" :items="productDetails" />

      <section class="detail-block">
        <h2>領取流程</h2>
        <ol>
          <li>點擊「領取優惠券」。</li>
          <li>輸入你的星巴克會員卡號進行資格核對。</li>
          <li>核對成功後，票券將發送至會員帳戶。</li>
        </ol>
        <p class="security-note">提醒：為保護個資，本頁不會要求輸入銀行卡號或帳戶密碼。</p>
      </section>

      <RelatedGrid title="更多精選星巴克" :items="relatedProducts" />
    </main>

    <BottomActionBar label="領取優惠券" @click="openClaimPanel" />

    <ClaimDialog
      :visible="openClaim"
      :card-number="cardNumber"
      :error-message="errorMessage"
      @close="closeClaimPanel"
      @submit="handleSubmit"
      @update:card-number="handleCardInput"
    />

    <SuccessDialog
      :visible="showSuccess"
      @close="closeSuccessPanel"
      @complete="resetFlow"
    />
  </div>
</template>

<style scoped>
:global(*) {
  box-sizing: border-box;
}

:global(html, body, #app) {
  min-height: 100%;
}

:global(body) {
  margin: 0;
  font-family: 'Noto Sans TC', sans-serif;
  background: #ededed;
  color: #1f1f1f;
}

.mobile-shell {
  width: min(100%, 414px);
  margin: 0 auto;
  background: #f7f7f7;
  min-height: 100vh;
  padding-bottom: 84px;
}

.detail-block {
  background: #fff;
  padding: 0.95rem 1rem;
  border-bottom: 1px solid #e7e7e7;
}

.detail-block p,
.detail-block li {
  margin: 0 0 0.45rem;
  font-size: 0.88rem;
  color: #444;
  line-height: 1.55;
}

ol {
  margin: 0.2rem 0 0;
  padding-left: 1.1rem;
}

.security-note {
  color: #9f2525;
  font-weight: 700;
}
</style>
