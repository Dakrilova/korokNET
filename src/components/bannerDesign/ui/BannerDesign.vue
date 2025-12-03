<template>
  <section class="design-course">

    <div class="hero-card">
      <div class="hero-left">
        <h1 class="hero-title">
          КУРСЫ ПО ВЕБ- И ГРАФИЧЕСКОМУ<br />
          ДИЗАЙНУ
        </h1>

        <p class="hero-subtitle">
          Научитесь создавать современные интерфейсы, разрабатывать визуальный стиль
          и работать с реальными проектами для портфолио под руководством наставника.
        </p>

        <div class="hero-tags">
          <button class="tag">UI/UX</button>
          <button class="tag">Figma</button>
          <button class="tag">Веб-дизайн</button>
          <button class="tag">Мобильные интерфейсы</button>
        </div>

        <div class="hero-actions">
          <button class="hero-btn-primary">Записаться на курс</button>
          <button class="hero-btn-secondary">Программа курса</button>
        </div>
      </div>

    </div>

    <div class="steps-section">
      <h2 class="steps-title">Что вы освоите на курсе дизайна</h2>

      <div class="steps-grid">

        <article class="step-card">
          <div class="step-number">1</div>
          <h3 class="step-title">Основы композиции и цвета</h3>
          <p class="step-text">
            Разберётесь с типографикой, сетками, контрастом и гармонией цвета,
            чтобы ваши макеты выглядели профессионально.
          </p>
        </article>

        <article class="step-card">
          <div class="step-number">2</div>
          <h3 class="step-title">UI/UX и прототипирование</h3>
          <p class="step-text">
            Научитесь создавать удобные интерфейсы, строить пользовательские сценарии
            и прототипы в Figma.
          </p>
        </article>


        <article class="step-card">
          <div class="step-number">3</div>
          <h3 class="step-title">Портфолио и реальные проекты</h3>
          <p class="step-text">
            Соберёте несколько законченных кейсов и подготовите портфолио для устройства
            на стажировку или работу.
          </p>
        </article>
      </div>
    </div>
  </section>
</template>

<script>

</script>

<style scoped>


.design-course {
  padding: 30px 16px 40px;
  background: var(--bg-light);
  display: flex;
  flex-direction: column;
  gap: 40px;
}

.hero-card {
  max-width: 1120px;
  margin: 0 auto;
  background: #ffffff;
  border-radius: 28px;
  padding: 28px 28px 28px 32px;
  display: grid;
  grid-template-columns: 1.3fr 1fr;
  gap: 24px;
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.12);
}

.hero-left {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.hero-title {
  margin: 0 0 14px;
  font-size: 26px;
  line-height: 1.25;
  font-weight: 800;
  text-transform: uppercase;
  color: var(--gray);
}

.hero-subtitle {
  margin: 0 0 16px;
  font-size: 14px;
  line-height: 1.6;
  color: var(--text-main);
  opacity: 0.9;
}

.hero-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 20px;
}

.tag {
  border-radius: 999px;
  border: 1px solid rgba(0, 0, 0, 0.06);
  padding: 6px 14px;
  background: #ffffff;
  font-size: 13px;
  cursor: default;
  color: var(--gray);
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.hero-btn-primary {
  border: none;
  border-radius: 999px;
  padding: 10px 22px;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  background: linear-gradient(135deg, var(--blue), var(--light-medium-blue));
  color: #ffffff;
  box-shadow: 0 10px 22px rgba(17, 96, 243, 0.45);
  transition: transform 0.15s ease, box-shadow 0.15s ease, opacity 0.15s ease;
}

.hero-btn-primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 14px 28px rgba(17, 96, 243, 0.55);
  opacity: 0.95;
}

.hero-btn-secondary {
  border-radius: 999px;
  padding: 10px 18px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  border: 1px solid rgba(0, 0, 0, 0.08);
  background: #ffffff;
  color: var(--gray);
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.hero-btn-secondary::after {
  content: "→";
  font-size: 14px;
}


.hero-right {
  display: flex;
  align-items: center;
  justify-content: center;
}

.hero-image {
  width: 100%;
  max-width: 360px;
  border-radius: 26px;
  padding: 12px;
  background: radial-gradient(circle at 0% 0%, var(--light-medium-blue), var(--blue));
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.18);
}

.hero-image img {
  width: 100%;
  display: block;
  border-radius: 20px;
}


.steps-section {
  max-width: 1120px;
  margin: 0 auto;
}

.steps-title {
  margin: 0 0 18px;
  font-size: 22px;
  font-weight: 700;
  color: var(--gray);
}

.steps-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
}

.step-card {
  background: #ffffff;
  border-radius: 20px;
  padding: 18px 18px 20px;
  box-shadow: 0 12px 26px rgba(0, 0, 0, 0.06);
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 8px;
  transition: 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
}

.step-number {
  width: 28px;
  height: 28px;
  border-radius: 50%;
  background: var(--blue);
  color: #ffffff;
  font-size: 15px;
  font-weight: 700;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 4px;
  transition:  0.2s ease, color 0.2s ease;
}

.step-title {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: var(--gray);
  transition: color 0.2s ease;
}

.step-text {
  margin: 0;
  font-size: 13px;
  line-height: 1.5;
  color: var(--text-main);
  opacity: 0.85;
  transition: color 0.2s ease, opacity 0.2s ease;
}

.step-card:hover {
  background: var(--blue);
  transform: translateY(-4px);
  box-shadow: 0 16px 32px rgba(17, 96, 243, 0.4);
}

.step-card:hover .step-title,
.step-card:hover .step-text {
  color: #ffffff;
  opacity: 1;
}

.step-card:hover .step-number {
  background: #ffffff;
  color: var(--blue);
}

@media (max-width: 960px) {
  .hero-card {
    grid-template-columns: 1fr;
    padding: 24px 20px;
  }

  .hero-right {
    order: -1;
  }

  .hero-title {
    font-size: 22px;
  }

  .steps-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .design-course {
    padding-inline: 12px;
  }

  .hero-card {
    padding: 20px 16px;
  }

  .hero-title {
    font-size: 20px;
  }

  .steps-grid {
    grid-template-columns: 1fr;
  }

  .hero-actions {
    flex-direction: column;
    align-items: stretch;
  }

  .hero-btn-primary,
  .hero-btn-secondary {
    width: 100%;
    justify-content: center;
    text-align: center;
  }
}
</style>