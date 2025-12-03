<template>
  <section class="db-course">
    <!-- HERO-БЛОК -->
    <div class="hero-card">
      <div class="hero-left">
        <h1 class="hero-title">
          КУРС ПО ПРОЕКТИРОВАНИЮ<br />
          БАЗ ДАННЫХ
        </h1>

        <p class="hero-subtitle">
          Научитесь правильно моделировать данные, строить связи между таблицами
          и создавать архитектуру БД, которая будет масштабируемой и понятной.
        </p>

        <div class="hero-tags">
          <button class="tag">ER-диаграммы</button>
          <button class="tag">Нормализация</button>
          <button class="tag">SQL / PostgreSQL</button>
        </div>

        <div class="hero-actions">
          <button class="hero-btn-primary">Записаться на курс</button>
          <button class="hero-btn-secondary">Программа курса</button>
        </div>
      </div>

      
    </div>

    <!-- КАК ПРОХОДИТ ОБУЧЕНИЕ -->
    <div class="steps-section">
      <h2 class="steps-title">Что вы освоите на курсе</h2>

      <div class="steps-grid">
        <!-- 1 -->
        <article class="step-card">
          <div class="step-number">1</div>
          <h3 class="step-title">Моделирование данных</h3>
          <p class="step-text">
            Определите сущности, атрибуты и связи между ними. Научитесь строить
            ER-диаграммы и превращать требования в структуру БД.
          </p>
        </article>

        <!-- 2 -->
        <article class="step-card">
          <div class="step-number">2</div>
          <h3 class="step-title">Нормализация</h3>
          <p class="step-text">
            Разберётесь с нормальными формами, избавитесь от избыточности данных
            и аномалий вставки, обновления и удаления.
          </p>
        </article>

        <!-- 3 -->
        <article class="step-card">
          <div class="step-number">3</div>
          <h3 class="step-title">Реализация и оптимизация</h3>
          <p class="step-text">
            Реализуете схему в SQL, создадите индексы, настроите ключи и
            ограничения, подготовите БД к реальной нагрузке.
          </p>
        </article>
      </div>
    </div>
  </section>
</template>

<script>

</script>

<style scoped>

.db-course {
  padding: 30px 16px 40px;
  background: var(--bg-light);
  display: flex;
  flex-direction: column;
  gap: 40px;
}

/* HERO */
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

/* STEPS */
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
  transition:  0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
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

/* Синие при наведении */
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

/* Адаптив */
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
  .db-course {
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