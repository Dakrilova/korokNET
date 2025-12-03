<template>
  <section class="cart">
    <div class="cart-container">
      <div class="cart-left">
        <h2 class="cart-left__title">
          СТАНЬТЕ ТВОРЦОМ СВОЕЙ ЖИЗНИ!<br />
          <span>А МЫ ВАМ В ЭТОМ ПОМОЖЕМ!</span>
        </h2>
        <p class="cart-left__text">
          Мы поможем вам освоить современные инструменты дизайна, программирования, основы баз данных, и научим создавать
          проекты, которые будут впечатлять клиентов и работодателей.
        </p>
        <p class="cart-left__text">
          Программа обучения включает практические задания, разбор реальных кейсов
          и поддержку наставников на каждом этапе.
        </p>
      </div>

      <div class="cart-right">
        <h3 class="cart-right__title">ЗАПИШИТЕСЬ НА КУРС</h3>
        <p></p>
        <button class="cart-right__button">
          ЗАПИСАТЬСЯ ОНЛАЙН
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>

<style>

.cart {
  margin: 30px 0;
  display: flex;
  justify-content: center;
}

.cart-container {
  width: 100%;
  max-width: 1100px;
  background: transparent;
  border-radius: 18px;
  overflow: visible;
  display: grid;
  grid-template-columns: 2fr 1.3fr;
  gap: 0;
  position: relative;
  padding: 0 20px;
  box-sizing: border-box;
}

.cart-left {
  background: var(--gray);
  color: var(--text-light);
  border-radius: 18px 0 0 18px;
  padding: 28px 32px;
  box-sizing: border-box;
  min-height: 200px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.cart-left__title {
  margin: 0 0 12px;
  font-size: 20px;
  line-height: 1.3;
  text-transform: uppercase;
}

.cart-left__title span {
  display: inline-block;
  font-weight: 700;
}

.cart-left__text {
  margin: 4px 0;
  font-size: 14px;
  line-height: 1.5;
  opacity: 0.9;
}

.cart-right {
  background: var(--blue);
  color: var(--text-light);
  border-radius: 0 18px 18px 0;
  padding: 28px 32px;
  box-sizing: border-box;
  min-height: 200px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.35);
  z-index: 1;
}

.cart-right__title {
  margin: 0 0 16px;
  font-size: 18px;
  line-height: 1.3;
  text-transform: uppercase;
}

.cart-right__phones {
  display: flex;
  flex-direction: column;
  gap: 4px;
  margin-bottom: 16px;
}

.cart-right__phones a {
  color: var(--text-light);
  text-decoration: none;
  font-weight: 600;
  font-size: 14px;
}

.cart-right__phones a:hover {
  text-decoration: underline;
}

.cart-right__button {
  margin-top: 4px;
  padding: 10px 18px;
  border-radius: 999px;
  border: none;
  background: #000000;
  color: var(--text-light);
  font-size: 13px;
  font-weight: 700;
  text-transform: uppercase;
  cursor: pointer;
  align-self: flex-start;
  transition: transform 0.15s ease, opacity 0.15s ease;
}

.cart-right__button:hover {
  transform: translateY(-1px);
  opacity: 0.9;
}

@media (max-width: 900px) {
  .cart-container {
    grid-template-columns: 1fr;
    padding: 0 12px;
  }

  .cart-left {
    border-radius: 18px 18px 0 0;
    padding: 20px 18px;
  }

  .cart-right {
    border-radius: 0 0 18px 18px;
    padding: 20px 18px 22px;
    margin-top: 0;
    align-items: flex-start;
  }

  .cart-right__button {
    width: 100%;
    text-align: center;
    align-self: stretch;
  }
}

@media (max-width: 600px) {
  .cart-left__title {
    font-size: 16px;
  }

  .cart-left__text {
    font-size: 13px;
  }

  .cart-right__title {
    font-size: 15px;
  }

  .cart-right__phones a {
    font-size: 13px;
  }
}
</style>