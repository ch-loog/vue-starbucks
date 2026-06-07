<template>
  <section class="hero-card" aria-labelledby="product-title">
    <div class="hero-visual" role="img" aria-label="星巴克拿鐵與起司蛋糕活動主圖">
      <p>感謝有你</p>
    </div>
  </section>
</template>

<style scoped>
.hero-card {
  background: #fff;
}

.hero-visual {
  height: 248px;
  margin: 0;
  background: linear-gradient(180deg, #f5dede 0%, #f7e8e2 100%);
  border-bottom: 1px solid #e7e7e7;
  display: grid;
  place-items: center;
  position: relative;
  overflow: hidden;
}

.hero-visual::before {
  content: '';
  width: 92px;
  height: 138px;
  background: linear-gradient(180deg, #fefefe 0%, #ececec 100%);
  border-radius: 0 0 44px 44px;
  box-shadow: inset 0 -18px 24px rgba(174, 118, 68, 0.25);
}

.hero-visual::after {
  content: '';
  position: absolute;
  bottom: 34px;
  left: 94px;
  width: 114px;
  height: 56px;
  background: #f6efcb;
  border: 2px solid #eadb98;
  border-radius: 8px;
  transform: skewX(-22deg);
}

.hero-visual p {
  position: absolute;
  top: 22px;
  font-size: 1.45rem;
  color: #ca8f81;
  letter-spacing: 0.08em;
}
</style>