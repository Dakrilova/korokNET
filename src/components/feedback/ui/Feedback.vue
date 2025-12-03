<template>
  <section class="feedback-section">
    <div class="feedback-card">
      <header class="feedback-header">
        <div>
          <p class="feedback-kicker">Korok.NET</p>
          <h2 class="feedback-title">Оставьте отзыв о нашей работе</h2>
          <p class="feedback-subtitle">
            Нам важно ваше мнение. Заполните форму, чтобы мы могли стать лучше.
          </p>
        </div>
      </header>
      <form class="feedback-form" @submit.prevent="handleSubmit" ref="formRef">
        <div class="form-group">
          <label class="form-label" for="name">Ваше имя</label>
          <input
            id="name"
            v-model="form.name"
            type="text"
            class="form-input"
            placeholder="Представьтесь, пожалуйста"
            required
          />
        </div>
        <div class="form-group">
          <label class="form-label" for="phone">Телефон</label>
          <div class="phone-wrapper">
            <div class="phone-prefix">
              <span>+7</span>
            </div>
            <input
              id="phone"
              v-model="form.phone"
              type="tel"
              class="form-input phone-input"
              placeholder="(999) 999-99-99"
              required
            />
          </div>
        </div>
        <div class="form-group">
          <label class="form-label" for="review">Отзыв</label>
          <textarea
            id="review"
            v-model="form.review"
            class="form-textarea"
            rows="5"
            placeholder="Поделитесь, что вам понравилось, а что можно улучшить..."
            required
          ></textarea>
        </div>
        <div class="form-actions">
          <button type="submit" class="submit-btn">
            Отправить отзыв
          </button>
        </div>
      </form>
    </div>
  </section>
</template>

<script setup>
import { reactive, ref } from 'vue'

const form = reactive({
  name: '',
  phone: '',
  review: ''
})


const formRef = ref(null)

const handleSubmit = () => {
  console.log('Отправка формы:', JSON.stringify(form, null, 2))
  alert('Спасибо за отзыв!')

  form.name = ''
  form.phone = ''
  form.review = ''
}

const scrollToForm = () => {
  if (formRef.value) {
    formRef.value.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}
</script>

<style scoped>
.feedback-section {
  min-height: 100vh;
  padding: 40px 16px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
  color: var(--indigo);
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

}

.feedback-card {
  width: 100%;
  max-width: 980px;
  background: var(--text-light);
  border-radius: 28px;
  box-shadow: 0 30px 80px rgba(15, 23, 42, 0.45);
  padding: 32px 32px 28px;
  box-sizing: border-box;
  border: 1px solid var(--light-medium-blue);
}


.feedback-header {
  display: grid;
  grid-template-columns: minmax(0, 2fr) minmax(0, 0.5fr);
  gap: 24px;
  align-items: stretch;
  margin-bottom: 28px;
}

.feedback-kicker {
  font-size: 13px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: #6b7280;
  margin: 0 0 6px;
}

.feedback-title {
  margin: 0 0 8px;
  font-size: 26px;
  line-height: 1.3;
  font-weight: 800;
  color: var(--text-main);
}

.feedback-subtitle {
  margin: 0;
  font-size: 14px;
  line-height: 1.5;
  color: var(--light-gray);
}

.feedback-form {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 18px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.form-label {
  font-size: 13px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: #6b7280;
}

.form-input,
.form-textarea {
  width: 100%;
  border-radius: 14px;
  border: 1px solid #e5e7eb;
  padding: 11px 12px;
  font-size: 14px;
  line-height: 1.4;
  background: #f9fafb;
  color: #111827;
  outline: none;
  transition: border 0.12s ease, box-shadow 0.12s ease, 0.12s ease;
  box-sizing: border-box;
}

.form-input::placeholder,
.form-textarea::placeholder {
  color: #9ca3af;
}

.form-input:focus,
.form-textarea:focus {
  border-color: #2563eb;
  background: #ffffff;
  box-shadow: 0 0 0 1px rgba(37, 99, 235, 0.3);
}


.phone-wrapper {
  display: flex;
  gap: 8px;
  align-items: stretch;
}

.phone-prefix {
  min-width: 58px;
  padding: 0 12px;
  border-radius: 14px;
  border: 1px solid #e5e7eb;
  background: #111827;
  color: #f9fafb;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  font-weight: 600;
}

.phone-input {
  flex: 1 1 auto;
}

.form-textarea {
  resize: vertical;
  min-height: 120px;
}

.form-actions {
  display: flex;
  justify-content: flex-end;
  margin-top: 4px;
}

.submit-btn {
  border: none;
  border-radius: 999px;
  padding: 11px 26px;
  font-size: 14px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  cursor: pointer;
  background: linear-gradient(135deg, #1d4ed8, #2563eb);
  color: #f9fafb;
  box-shadow: 0 12px 30px rgba(37, 99, 235, 0.55);
  transition: transform 0.12s ease, box-shadow 0.12s ease, filter 0.12s ease;
}

.submit-btn:hover {
  transform: translateY(-1px);
  filter: brightness(1.03);
  box-shadow: 0 18px 40px rgba(37, 99, 235, 0.7);
}

.submit-btn:active {
  transform: translateY(0);
  box-shadow: 0 10px 24px rgba(37, 99, 235, 0.65);
}


</style>