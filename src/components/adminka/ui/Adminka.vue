<template>
  <section class="screen">
    <div class="shell">
      <aside class="sidebar">
        <div class="logo">Korok.NET</div>
        <nav class="menu">
          <button class="menu-item menu-item--active">Заявки</button>
          <button class="menu-item">Отзывы</button>
          <button class="menu-item">Курсы</button>
          <button class="menu-item">Пользователи</button>
        </nav>
        <div class="sidebar-footer">
          <p class="sidebar-caption">Модуль управления заявками</p>
        </div>
      </aside>
      <main class="main">
        <header class="page-header">
          <div>
            <p class="page-kicker">Админ-панель</p>
            <h1 class="page-title">Заявки на обучение</h1>
            <p class="page-subtitle">
            </p>
          </div>

          <div class="page-header-aside">
            <div class="stat-card stat-card--primary">
              <span class="stat-label">Всего заявок</span>
              <span class="stat-value">128</span>
            </div>
            <div class="stat-card">
              <span class="stat-label">Новые</span>
              <span class="stat-value">14</span>
            </div>
          </div>
        </header>
        <section class="card filters-card">
          <div class="filters-row">
            <div class="filter-group">
              <label class="filter-label">Статус</label>
              <div class="status-pills">
                <button class="pill pill--active">Новая</button>
                <button class="pill">Идёт обучение</button>
                <button class="pill">Обучение завершено</button>
                <button class="pill">Отклонена</button>
              </div>
            </div>
            <div class="filter-group">
              <label class="filter-label">Курс</label>
              <select class="select">
                <option>Все курсы</option>
                <option>Python с нуля</option>
                <option>Веб-разработка</option>
                <option>Data Science</option>
              </select>
            </div>
            <div class="filter-group">
              <label class="filter-label">ФИО или логин</label>
              <input class="input" type="text" placeholder="ФИО или логин" />
            </div>
            <div class="filter-group">
              <label class="filter-label">Дата создания / начала</label>
              <div class="date-row">
                <input class="input input--date" type="date" />
                <span class="date-separator">—</span>
                <input class="input input--date" type="date" />
              </div>
            </div>
          </div>
          <div class="filters-footer">
            <button class="btn btn-ghost">Сбросить фильтры</button>
            <button class="btn btn-primary">Применить</button>
          </div>
        </section>
        <section class="card table-card">
          <header class="table-header">
            <div class="table-header-left">
              <h2 class="table-title">Таблица всех заявок</h2>
              <p class="table-caption">
              </p>
            </div>
            <div class="table-header-right">
              <div class="bulk-status">
                <span class="bulk-label">Изменить статус выбранных</span>
                <select class="select select--compact">
                  <option>Выберите статус</option>
                  <option>Новая</option>
                  <option>Идёт обучение</option>
                  <option>Обучение завершено</option>
                  <option>Отклонена</option>
                </select>
                <button class="btn btn-primary btn--compact">
                  Сохранить
                </button>
              </div>
            </div>
          </header>

          <div class="table-wrapper">
            <table class="table">
              <thead>
                <tr>
                  <th class="th th--checkbox">
                    <input type="checkbox" />
                  </th>
                  <th class="th">Пользователь</th>
                  <th class="th">Курс</th>
                  <th class="th">Дата начала</th>
                  <th class="th">Способ оплаты</th>
                  <th class="th">Текущий статус</th>
                  <th class="th th--actions">Действия</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <td class="td td--checkbox"><input type="checkbox" /></td>
                  <td class="td">
                    <div class="user-cell">
                      <span class="user-name">Иванов Иван</span>
                      <span class="user-login">@ivanov</span>
                    </div>
                  </td>
                  <td class="td">Курс по программированию с нуля</td>
                  <td class="td">12.03.2025</td>
                  <td class="td">Онлайн-оплата</td>
                  <td class="td">
                    <span class="status-badge status-badge--new">Новая</span>
                  </td>
                  <td class="td td--actions">
                    <div class="row-actions">
                      <select class="select select--tiny">
                        <option>Новая</option>
                        <option>Идёт обучение</option>
                        <option>Обучение завершено</option>
                        <option>Отклонена</option>
                      </select>
                      <button class="btn-link">Сохранить</button>
                    </div>
                  </td>
                </tr>
                <tr>
                  <td class="td td--checkbox"><input type="checkbox" /></td>
                  <td class="td">
                    <div class="user-cell">
                      <span class="user-name">Петрова Анна</span>
                      <span class="user-login">@apetrova</span>
                    </div>
                  </td>
                  <td class="td">Веб-разработка</td>
                  <td class="td">25.02.2025</td>
                  <td class="td">Рассрочка</td>
                  <td class="td">
                    <span class="status-badge status-badge--progress">Идёт обучение</span>
                  </td>
                  <td class="td td--actions">
                    <div class="row-actions">
                      <select class="select select--tiny">
                        <option>Идёт обучение</option>
                        <option>Новая</option>
                        <option>Обучение завершено</option>
                        <option>Отклонена</option>
                      </select>
                      <button class="btn-link">Сохранить</button>
                    </div>
                  </td>
                </tr>
                <tr>
                  <td class="td td--checkbox"><input type="checkbox" /></td>
                  <td class="td">
                    <div class="user-cell">
                      <span class="user-name">Смирнов Дмитрий</span>
                      <span class="user-login">@dsmirnov</span>
                    </div>
                  </td>
                  <td class="td">Data Science</td>
                  <td class="td">10.01.2025</td>
                  <td class="td">Безналичный расчёт</td>
                  <td class="td">
                    <span class="status-badge status-badge--done">Обучение завершено</span>
                  </td>
                  <td class="td td--actions">
                    <div class="row-actions">
                      <select class="select select--tiny">
                        <option>Обучение завершено</option>
                        <option>Новая</option>
                        <option>Идёт обучение</option>
                        <option>Отклонена</option>
                      </select>
                      <button class="btn-link">Сохранить</button>
                    </div>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
          <footer class="pagination">
            <div class="pagination-info">
              Показано 1–10 из 128 заявок
            </div>
            <div class="pagination-controls">
              <button class="page-btn page-btn--ghost" disabled>‹</button>
              <button class="page-btn page-btn--active">1</button>
              <button class="page-btn page-btn--ghost">2</button>
              <button class="page-btn page-btn--ghost">3</button>
              <span class="page-ellipsis">…</span>
              <button class="page-btn page-btn--ghost">13</button>
              <button class="page-btn page-btn--ghost">›</button>
            </div>
            <div class="pagination-size">
              <span>На странице:</span>
              <select class="select select--compact">
                <option>10</option>
                <option>20</option>
                <option>50</option>
              </select>
            </div>
          </footer>
        </section>
        <section class="card reviews-card">
          <header class="reviews-header">
            <div>
              <h2 class="table-title">Модуль просмотра отзывов</h2>
            </div>
            <button class="btn btn-ghost">Перейти к отзывам</button>
          </header>
          <div class="reviews-placeholder">
            <p>Список отзывов пока не настроен.</p>
            <p class="muted">
              Когда логика будет подключена, здесь появятся карточки отзывов, фильтры и
              поиск по курсам и авторам.
            </p>
          </div>
        </section>
      </main>
    </div>
    <div class="toast">
      Статус обновлён
    </div>
  </section>
</template>

<style scoped>
.screen {
  min-height: 100vh;
  margin: 0;
  padding: 24px;
  box-sizing: border-box;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  color: #0f172a;
}
.shell {
  max-width: 1400px;
  margin: 0 auto;
  border-radius: 28px;
  overflow: hidden;
  backdrop-filter: blur(18px);
  display: grid;
  grid-template-columns: 250px minmax(0, 1fr);
}
.sidebar {
  padding: 22px 18px 16px;
  display: flex;
  flex-direction: column;
  border-right: 1px solid rgba(148, 163, 184, 0.25);
  background: var(--dark-blue);
}
.logo {
  font-weight: 800;
  font-size: 20px;
  color: #e5f2ff;
  letter-spacing: 0.06em;
  margin-bottom: 20px;
}
.menu {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: auto;
}
.menu-item {
  border: none;
  border-radius: 999px;
  padding: 8px 12px;
  text-align: left;
  background: transparent;
  color: #cbd5f5;
  font-size: 14px;
  cursor: pointer;
}
.menu-item:hover {
  background: rgba(43, 110, 255);
  transform: translateX(1px);
}
.menu-item--active {
  color: #f9fafb;
   background: var(--blue);
  box-shadow: 0 8px 20px rgba(42, 109, 255, 0.6);
}
.sidebar-footer {
  margin-top: 20px;
}
.sidebar-caption {
  font-size: 12px;
  color: #9ca3af;
}
.main {
  padding: 22px 24px 22px;
  color: #000000;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
.page-header {
  display: flex;
  justify-content: space-between;
  gap: 24px;
  align-items: flex-start;
}
.page-kicker {
  letter-spacing: 0.16em;
  font-size: 11px;
  color: #000000;
  margin: 0 0 4px;
}
.page-title {
  margin: 0 0 6px;
  font-size: 24px;
  font-weight: 800;
  color: #000000;
}
.page-subtitle {
  margin: 0;
  font-size: 13px;
  color: #000000;
}
.page-header-aside {
  display: flex;
  gap: 10px;
}
.stat-card {
  min-width: 110px;
  padding: 8px 12px;
  border-radius: 16px;
  background: rgba(15, 23, 42, 0.85);
  border: 1px solid rgba(148, 163, 184, 0.35);
  display: flex;
  flex-direction: column;
  gap: 2px;
}
.stat-card--primary {
  background: linear-gradient(135deg, #1d4ed8, #2563eb);
  border-color: transparent;
  box-shadow: 0 14px 30px rgba(37, 99, 235, 0.8);
}
.stat-label {
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  color: #ffffff;
}
.stat-value {
  font-size: 20px;
  font-weight: 700;
  color: #ffffff;
}
.card {
  border-radius: 22px;
  border: 1px solid rgba(148, 163, 184, 0.35);
  padding: 18px 18px 16px;
}
.filters-card {
  display: flex;
  flex-direction: column;
  gap: 14px;
}
.filters-row {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 16px;
}
.filter-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.filter-label {
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  color: #000000;
}

.status-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.pill {
  border-radius: 999px;
  border: 1px solid rgba(148, 163, 184, 0.55);
  padding: 6px 11px;
  font-size: 12px;
  color: #000000;
  cursor: pointer;
  transition: background 0.12s ease, border 0.12s ease, box-shadow 0.12s ease, transform 0.1s ease;
}
.pill:hover {
  border-color: #60a5fa;
  box-shadow: 0 6px 16px rgba(37, 99, 235, 0.7);
  transform: translateY(-1px);
}
.pill--active {
  background: linear-gradient(135deg, #1d4ed8, #2563eb);
  border-color: transparent;
  box-shadow: 0 10px 26px rgba(37, 99, 235, 0.85);
}
.input,
.select {
    max-width: 600px;
  border-radius: 12px;
  border: 1px solid rgba(148, 163, 184, 0.6);
  padding: 8px 11px;
  font-size: 13px;
  color: #000000;
  outline: none;
}
.input::placeholder {
  color: #000000;
}
.input:focus,
.select:focus {
  border-color: #60a5fa;
  box-shadow: 0 0 0 1px rgba(37, 99, 235, 0.5);
}
.date-row {
  display: flex;
  align-items: center;
  gap: 6px;
}
.input--date {
  padding-right: 6px;
}
.date-separator {
  font-size: 13px;
  color: #000000;
}
.filters-footer {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}
.btn {
  border-radius: 999px;
  border: 1px solid transparent;
  padding: 8px 16px;
  font-size: 12px;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  font-weight: 700;
  cursor: pointer;
  transition: 0.12s ease, color 0.12s ease, box-shadow 0.12s ease, transform 0.1s ease, border 0.12s ease;
}
.btn-primary {
  background: linear-gradient(135deg, #1d4ed8, #2563eb);
  color: #f9fafb;
  box-shadow: 0 10px 30px rgba(37, 99, 235, 0.8);
}
.btn-primary:hover {
  transform: translateY(-1px);
  box-shadow: 0 14px 40px rgba(37, 99, 235, 1);
}
.btn-ghost {
  background: transparent;
  color: #cbd5f5;
  border-color: rgba(148, 163, 184, 0.6);
}
.btn-ghost:hover {
  background: rgba(78, 127, 243, 0.9);
}

.btn--compact {
  padding: 7px 14px;
  font-size: 11px;
}

.btn-link {
  border: none;
  background: transparent;
  color: #93c5fd;
  font-size: 12px;
  cursor: pointer;
  padding: 0 2px;
  text-decoration: underline;
}

.btn-link:hover {
  color: #bfdbfe;
}

.table-card {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.table-header {
  display: flex;
  justify-content: space-between;
  gap: 16px;
  align-items: flex-start;
}

.table-title {
  margin: 0;
  font-size: 16px;
  font-weight: 700;
  color: #000000;
}

.table-caption {
  margin: 0;
  font-size: 12px;
  color: #000000;
}

.table-header-right {
  display: flex;
  align-items: center;
}

.bulk-status {
  display: flex;
  align-items: center;
  gap: 8px;
}

.bulk-label {
  font-size: 11px;
  color: #000000;
}

.select--compact {
  width: 150px;
  padding-top: 6px;
  padding-bottom: 6px;
  font-size: 12px;
}

.table-wrapper {
  border-radius: 18px;
  overflow: hidden;
}

.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13px;
}

.th,
.td {
  padding: 10px 12px;
  text-align: left;
  border-bottom: 1px solid rgba(31, 41, 55, 1);
}

.th {
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  color: #000000;
}

.td {
  color: #000000;
}

.th--checkbox,
.td--checkbox {
  width: 36px;
}

.th--actions,
.td--actions {
  width: 220px;
}

.user-cell {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.user-name {
  font-weight: 600;
  color: #000000;
}

.user-login {
  font-size: 11px;
  color: #000000;
}

.status-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 999px;
  padding: 3px 10px;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.12em;
}

.status-badge--new {
  background: rgba(59, 130, 246, 0.15);
  color: #bfdbfe;
  border: 1px solid rgba(59, 130, 246, 0.7);
}

.status-badge--progress {
  background: rgba(234, 179, 8, 0.15);
  color: #facc15;
  border: 1px solid rgba(234, 179, 8, 0.7);
}

.status-badge--done {
  background: rgba(16, 185, 129, 0.15);
  color: #6ee7b7;
  border: 1px solid rgba(16, 185, 129, 0.7);
}

.row-actions {
  display: flex;
  align-items: center;
  gap: 6px;
}

.select--tiny {
  width: 150px;
  padding-top: 5px;
  padding-bottom: 5px;
  font-size: 12px;
}

.pagination {
  display: grid;
  grid-template-columns: minmax(0, 1.2fr) minmax(0, 1.1fr) minmax(0, 0.9fr);
  align-items: center;
  gap: 10px;
  padding-top: 6px;
}

.pagination-info {
  font-size: 12px;
  color: #9ca3af;
}

.pagination-controls {
  display: flex;
  justify-content: center;
  gap: 4px;
}

.page-btn {
  min-width: 26px;
  height: 26px;
  border-radius: 999px;
  border: 1px solid transparent;
  background: transparent;
  color: #cbd5f5;
  font-size: 12px;
  cursor: pointer;
  transition: 0.12s ease, border 0.12s ease, transform 0.1s ease;
}

.page-btn--ghost {
  border-color: rgba(148, 163, 184, 0.7);
}

.page-btn--ghost:hover {
  border-color: #60a5fa;
  transform: translateY(-1px);
}

.page-btn--active {
  background: linear-gradient(135deg, #1d4ed8, #2563eb);
  border-color: transparent;
  color: #f9fafb;
  box-shadow: 0 10px 26px rgba(37, 99, 235, 0.9);
}

.page-ellipsis {
  font-size: 12px;
  color: #9ca3af;
  padding: 0 2px;
}

.pagination-size {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  gap: 6px;
  font-size: 12px;
  color: #cbd5f5;
}

.reviews-card {
  margin-top: 2px;
}

.reviews-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
}

.reviews-placeholder {
  margin-top: 10px;
  padding: 12px 14px;
  border-radius: 16px;
  border: 1px dashed rgba(148, 163, 184, 0.65);
  font-size: 13px;
}

.reviews-placeholder p {
  margin: 0 0 4px;
}

.reviews-placeholder .muted {
  color: #9ca3af;
  margin: 0;
}

.toast {
  position: fixed;
  right: 32px;
  bottom: 28px;
  padding: 10px 18px;
  border-radius: 999px;
  background: rgba(16, 185, 129, 0.12);
  border: 1px solid rgba(16, 185, 129, 0.9);
  color: #bbf7d0;
  font-size: 13px;
  box-shadow: 0 14px 30px rgba(15, 23, 42, 0.8);
  backdrop-filter: blur(14px);
}

/* Адаптив */
@media (max-width: 980px) {
  .shell {
    grid-template-columns: minmax(0, 1fr);
  }

  .sidebar {
    flex-direction: row;
    align-items: center;
    gap: 12px;
  }

  .menu {
    flex-direction: row;
    flex-wrap: wrap;
  }

  .sidebar-footer {
    display: none;
  }
}

@media (max-width: 768px) {
  .screen {
    padding: 16px;
  }

  .main {
    padding: 16px;
  }

  .page-header {
    flex-direction: column;
  }

  .filters-row {
    grid-template-columns: minmax(0, 1fr);
  }

  .table-header {
    flex-direction: column;
  }

  .pagination {
    grid-template-columns: minmax(0, 1fr);
    justify-items: flex-start;
  }

  .pagination-controls {
    justify-content: flex-start;
  }

  .toast {
    right: 16px;
    left: 16px;
    text-align: center;
  }
}
</style>
