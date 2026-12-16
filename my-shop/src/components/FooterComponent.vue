<template>
  <footer class="footer">
    <div class="footer-inner">
      <div class="footer-brand">
        <span class="footer-mark">M</span>
        <div>
          <strong>My Shop</strong>
          <span>Техніка для щоденного життя</span>
        </div>
      </div>
      <p>© 2026 Усі права захищено</p>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  margin-top: auto;
  background: #171717;
  color: #d4d4d4;
}

.footer-inner {
  width: min(1180px, calc(100% - 32px));
  min-height: 100px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.footer-brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.footer-brand div {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.footer-brand strong {
  color: #fff;
  font-size: 16px;
}

.footer-brand span:not(.footer-mark) {
  font-size: 12px;
}

.footer-mark {
  display: grid;
  width: 38px;
  height: 38px;
  place-items: center;
  border-radius: 11px;
  background: #b91c1c;
  color: #fff;
  font-weight: 800;
}

p {
  margin: 0;
  font-size: 13px;
}

@media (max-width: 600px) {
  .footer-inner {
    padding: 20px 0;
    flex-direction: column;
    text-align: center;
  }

  .footer-brand {
    flex-direction: column;
  }
}
</style>
