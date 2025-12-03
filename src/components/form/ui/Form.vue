<template>
  <div class="page">
    <div class="page-inner">
      <h1 class="page-title">ЗАПИСАТЬСЯ НА КУРС</h1>
      <div class="content">
        <section class="form-wrapper">
          <form class="card" @submit.prevent="handleSubmit">
            <div class="row">
              <div class="field">
                <label>Выберите дату начала курса*</label>
                <input v-model="form.date" type="date" />
              </div>
              </div>
               <div class="row">
              <div class="field">
                <label>Выберите курс*</label>
                <div class="select-wrapper">
                  <select v-model="form.serviceType">
                    <option value="Основы алгоритмизации и программирования">Основы алгоритмизации и программирования</option>
                    <option value="Основы веб-дизайна">Основы веб-дизайна</option>
                    <option value="Основы проектирования баз данных">Основы проектирования баз данных</option>
                  </select>
                  <span class="select-arrow">▾</span>
                </div>
              </div>
            </div>
            <div class="row">
              <div class="field">
                <label>Выберите способ оплаты*</label>
                <div class="select-wrapper">
                  <select v-model="form.pay">
                    <option value="Перевод по телефону">Перевод по телефону</option>
                    <option value="Наличные">Наличные</option>
                  </select>
                  <span class="select-arrow">▾</span>
                </div>
              </div>
            </div>
            <p class="small-text">
              Поля, помеченные звездочкой (*), обязательны для заполнения.
            </p>

            <p class="small-text">
              Нажимая на кнопку, вы даете согласие на обработку своих
              персональных данных и соглашаетесь с политикой конфиденциальности.
            </p>

            <div class="actions">
              <button type="submit" class="submit-btn">
                ЗАПИСАТЬСЯ
              </button>
            </div>
          </form>
        </section>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const form = reactive({
  date: '',
  serviceType: '',
  pay: '',
})

const handleSubmit = () => {
  console.log('Отправка формы', { ...form })
  alert('Форма отправлена (демо).')
}
</script>

<style scoped>
.page {
  min-height: 100vh;
  background: #ffffff;
  display: flex;
  justify-content: center;
  padding: 40px 16px;
  box-sizing: border-box;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial,
    sans-serif;
}

.page-inner {
  max-width: 800px;
  width: 100%;
}

.page-title {
  text-align: center;
  font-size: 32px;
  margin-bottom: 32px;
  letter-spacing: 0.05em;
}

.content {
  display: flex;
  gap: 32px;
}

.form-wrapper {
  flex: 1 1 55%;
  
}

.card {
  background: #ffffff;
  border-radius: 16px;
  padding: 28px 32px 32px;
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.06);
  box-sizing: border-box;
  border: 1px solid var(--light-medium-blue);
}

.row {
  display: flex;
  gap: 16px;
}

.field {
  display: flex;
  flex-direction: column;
  margin-bottom: 16px;
  flex: 1;
}

.field label {
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #7d8591;
  margin-bottom: 6px;
}

input,
select {
  border-radius: 3px;
  border: 1px solid #d7dde5;
  padding: 8px 10px;
  font-size: 14px;
  outline: none;
  box-sizing: border-box;
  width: 100%;
}

input:focus,
select:focus {
  border-color: #3c8fdc;
}

.select-wrapper {
  position: relative;
}

.select-wrapper select {
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
}

.select-arrow {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  pointer-events: none;
  font-size: 12px;
  color: #7d8591;
}

.small-text {
  font-size: 11px;
  color: #25a4ff;
  line-height: 1.4;
  margin-top: 8px;
}

.actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 20px;
}

.submit-btn {
  border: none;
  padding: 10px 26px;
  border-radius: 999px;
  background: #1c5fd1;
  color: #fff;
  font-weight: 600;
  font-size: 13px;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
}

.submit-btn:hover {
  background: #174ea8;
}

@media (max-width: 900px) {
  .content {
    flex-direction: column;
  }

  .card {
    padding: 20px 18px 24px;
  }
}
</style>
