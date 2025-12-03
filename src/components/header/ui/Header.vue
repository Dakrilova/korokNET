<script setup>

</script>

<template>
     <header class="app-header">
    <div class="app-header__logo">
      <div class="logo-mark">Korok.NET</div>
      </div>

    <nav class="app-header__actions">
      <button class="btn btn--secondary">Мои заявки</button>
      <button class="btn btn--ghost">Выход</button>
    </nav>
  </header>
</template>

<style scoped>
.app-header {
  background: linear-gradient(
    135deg,
    var(--dark-blue),
    var(--light-medium-blue)
  );
  color: #ffffff;
  padding: 12px 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.25);
  position: sticky;
  top: 0;
  z-index: 100;
}

.app-header__logo {
  display: flex;
  align-items: center;
  gap: 10px;
}

.logo-mark {
font-size: 24px;
}

.app-header__actions {
  display: flex;
  align-items: center;
  gap: 10px;
}


.btn {
  border-radius: 999px;
  padding: 8px 18px;
  border: none;
  cursor: pointer;
  font-size: 14px;
  font-weight: 500;
  transition:
    transform 0.12s ease,
    box-shadow 0.12s ease,
    background-color 0.12s ease,
    color 0.12s ease,
    border-color 0.12s ease;
  white-space: nowrap;

  background: var(--dark-medium-blue); 
  color: var(--light-blue);           
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.25);
}

.btn:hover {
  background: var(--light-blue);         
  color: var(--dark-medium-blue);          
  border-color: var(--dark-medium-blue);
}

.btn:active {
  transform: translateY(1px) scale(0.99);
  box-shadow: none;
}

/* адаптив */
@media (max-width: 600px) {
  .app-header {
    padding: 10px 16px;
  }

  .logo-subtext {
    display: none;
  }

  .btn {
    padding: 7px 12px;
    font-size: 13px;
  }
}

@media(max-width: 485px){
  .logo-mark{
    font-size: 18px;
  }
}

</style>
