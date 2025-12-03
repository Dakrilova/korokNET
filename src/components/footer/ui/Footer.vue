<template>
  <footer class="app-footer">
    <div class="footer-inner">
      <div class="footer-brand">
        <h2>Korok.NET</h2>
        <p>Развивай свои навыки вместе с нами!</p>
      </div>

      <nav class="footer-nav">
        <a href="#">Главная</a>
        <a href="#">О нас</a>
        <a href="#">Контакты</a>
      </nav>

      <div class="footer-copy">
        © 2025 Korok.NET. Все права защищены.
      </div>
    </div>
  </footer>
</template>

<script setup>

</script>

<style scoped>


html,
body,
#app {
  height: 100%;
  margin: 0;
}

body {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
}

.page {
  min-height: 100vh;        
  display: flex;
  flex-direction: column;
}

.content {
  flex: 1 0 auto;           
  padding: 24px;
}


.app-footer {
  flex-shrink: 0;           
  width: 100%;
  height: 200px;            
  background-color: var(--gray);
  color: var(--light-medium-blue);
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
}

.footer-inner {
  width: 100%;
  max-width: 1200px;
  padding: 0 24px;
  display: grid;
  grid-template-columns: 2fr 1.5fr;
  grid-template-rows: auto auto;
  gap: 12px 24px;
}

.footer-brand h2 {
  margin: 0;
  font-size: 24px;
  font-weight: 700;
}

.footer-brand p {
  margin: 4px 0 0;
  font-size: 14px;
  opacity: 0.9;
}

.footer-nav {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 16px;
  font-size: 14px;
}

.footer-nav a {
  text-decoration: none;
  color: var(--light-medium-blue);
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.footer-nav a:hover {
  opacity: 0.8;
  transform: translateY(-1px);
}

.footer-copy {
  grid-column: 1 / -1;
  font-size: 12px;
  opacity: 0.8;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  padding-top: 8px;
}


@media (max-width: 768px) {
  .footer-inner {
    grid-template-columns: 1fr;
    grid-template-rows: auto auto auto;
    text-align: center;
  }

  .footer-nav {
    justify-content: center;
  }
}
</style>