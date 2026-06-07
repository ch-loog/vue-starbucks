<template>
  <header class="app-bar">
    <button class="icon-btn" type="button" aria-label="返回">&lt;</button>
    <strong>LINE 禮物</strong>
    <button class="icon-btn" type="button" aria-label="搜尋">⌕</button>
  </header>
</template>

<style scoped>
.app-bar {
  position: sticky;
  top: 0;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.72rem 0.85rem;
  background: #fff;
  border-bottom: 1px solid #e7e7e7;
}

.icon-btn {
  border: none;
  background: transparent;
  font-size: 1rem;
  color: #4d4d4d;
}
</style>