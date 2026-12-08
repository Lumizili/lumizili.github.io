<template>
  <footer class="app-footer">
    <div class="footer-bottom">
      <p>© {{ new Date().getFullYear() }} Lumizili. All rights reserved.</p>
      <p>Official Product Manuals &amp; User Guides</p>
    </div>
  </footer>
</template>

<script setup>
</script>

<style scoped>
.app-footer {
  margin-top: clamp(54px, 7vw, 92px);
  padding: 24px clamp(18px, 4vw, 42px);
  color: var(--color-text);
  background: rgba(255, 255, 255, 0.62);
  border: 1px solid rgba(148, 163, 184, 0.18);
  border-radius: 8px;
  box-shadow: var(--shadow-sm);
  backdrop-filter: blur(16px);
}

.footer-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  color: var(--color-text-muted);
}

.footer-bottom p {
  margin: 0;
  font-size: 13px;
  font-weight: 700;
}

@media (max-width: 768px) {
  .footer-bottom {
    align-items: flex-start;
    flex-direction: column;
    gap: 8px;
  }
}
</style>