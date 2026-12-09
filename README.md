<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Политика конфиденциальности — AuPlayer</title>
<style>
  :root {
    --bg: #f5f6fa;
    --card: #ffffff;
    --text: #1f2430;
    --muted: #5b6472;
    --accent: #ff6b5e;
    --border: #e6e8ee;
    --code-bg: #f0f2f7;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #14161c;
      --card: #1c1f27;
      --text: #e8eaf0;
      --muted: #9aa3b2;
      --accent: #ff8a7f;
      --border: #2a2f3a;
      --code-bg: #232833;
    }
  }
  * { box-sizing: border-box; }
  html, body { margin: 0; padding: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.65;
    font-size: 16px;
    -webkit-font-smoothing: antialiased;
  }
  .container {
    max-width: 820px;
    margin: 0 auto;
    padding: 32px 20px 64px;
  }
  header {
    text-align: center;
    margin-bottom: 32px;
    padding-bottom: 24px;
    border-bottom: 1px solid var(--border);
  }
  header h1 {
    font-size: 2rem;
    margin: 0 0 8px;
    font-weight: 700;
    letter-spacing: -0.02em;
  }
  header .subtitle {
    color: var(--muted);
    font-size: 0.95rem;
    margin: 0;
  }
  header .app-badge {
    display: inline-block;
    margin-top: 14px;
    padding: 6px 14px;
    background: var(--accent);
    color: #fff;
    border-radius: 999px;
    font-size: 0.85rem;
    font-weight: 600;
  }
  .card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 16px;
    padding: 28px 28px;
    margin-bottom: 20px;
    box-shadow: 0 4px 16px rgba(0,0,0,0.04);
  }
  @media (prefers-color-scheme: dark) {
    .card { box-shadow: 0 4px 16px rgba(0,0,0,0.3); }
  }
  h2 {
    font-size: 1.35rem;
    margin: 0 0 14px;
    font-weight: 700;
    letter-spacing: -0.01em;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  h2::before {
    content: "";
    display: inline-block;
    width: 4px;
    height: 22px;
    background: var(--accent);
    border-radius: 2px;
  }
  h3 {
    font-size: 1.05rem;
    margin: 20px 0 8px;
    font-weight: 600;
    color: var(--text);
  }
  p { margin: 0 0 12px; }
  ul, ol { margin: 0 0 12px; padding-left: 22px; }
  li { margin-bottom: 6px; }
  a {
    color: var(--accent);
    text-decoration: none;
    font-weight: 500;
  }
  a:hover { text-decoration: underline; }
  code {
    background: var(--code-bg);
    padding: 2px 6px;
    border-radius: 5px;
    font-family: "SF Mono", Consolas, Monaco, monospace;
    font-size: 0.88em;
  }
  .muted {
    color: var(--muted);
    font-size: 0.92rem;
  }
  .callout {
    background: var(--code-bg);
    border-left: 4px solid var(--accent);
    padding: 14px 18px;
    border-radius: 8px;
    margin: 16px 0;
    font-size: 0.95rem;
  }
  .info-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 10px;
    margin: 12px 0;
  }
  .info-row {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    padding: 10px 14px;
    background: var(--code-bg);
    border-radius: 8px;
    font-size: 0.93rem;
  }
  .info-row .label { color: var(--muted); }
  .info-row .value { font-weight: 600; text-align: right; word-break: break-word; }
  footer {
    text-align: center;
    margin-top: 40px;
    padding-top: 24px;
    border-top: 1px solid var(--border);
    color: var(--muted);
    font-size: 0.88rem;
  }
  .toc {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 6px 20px;
  }
  .toc li { margin: 0; font-size: 0.93rem; }
  .toc a { color: var(--text); font-weight: 500; }
  .toc a:hover { color: var(--accent); }
  @media (max-width: 560px) {
    .toc { grid-template-columns: 1fr; }
    .container { padding: 24px 16px 48px; }
    .card { padding: 22px 18px; }
    header h1 { font-size: 1.6rem; }
  }
</style>
</head>
<body>
<div class="container">

  <header>
    <h1>Политика конфиденциальности</h1>
    <p class="subtitle">vitalab · AuPlayer</p>
    <span class="app-badge">Локальный офлайн-аудиоплеер</span>
  </header>

  <div class="card">
    <h2>Общие сведения</h2>
    <p>Настоящая Политика конфиденциальности описывает, как приложение <strong>AuPlayer</strong> (далее — «Приложение»), разработанное <strong>vitalab</strong> (далее — «Разработчик»), обрабатывает информацию пользователя.</p>
    <div class="info-grid">
      <div class="info-row"><span class="label">Дата вступления в силу</span><span class="value">[дата]</span></div>
      <div class="info-row"><span class="label">Последнее обновление</span><span class="value">[дата]</span></div>
      <div class="info-row"><span class="label">Приложение</span><span class="value">AuPlayer (auplayer)</span></div>
      <div class="info-row"><span class="label">Разработчик</span><span class="value">vitalab</span></div>
      <div class="info-row"><span class="label">Контакт</span><span class="value">vitalab.dev@gmail.com</span></div>
    </div>
    <p class="muted">Приложение AuPlayer — локальный офлайн-аудиоплеер профессионального уровня, предназначенный для воспроизведения аудиофайлов, хранящихся на устройстве пользователя.</p>
  </div>

  <div class="card">
    <h2>Содержание</h2>
    <ul class="toc">
      <li><a href="#features">Возможности</a></li>
      <li><a href="#tech">Технологии</a></li>
      <li><a href="#data">Обрабатываемые данные</a></li>
      <li><a href="#permissions">Разрешения</a></li>
      <li><a href="#not-collected">Что не собирается</a></li>
      <li><a href="#export">Экспорт данных</a></li>
      <li><a href="#security">Безопасность</a></li>
      <li><a href="#children">Дети</a></li>
      <li><a href="#changes">Изменения</a></li>
      <li><a href="#contacts">Контакты</a></li>
    </ul>
  </div>

  <div class="card" id="features">
    <h2>Основные возможности приложения</h2>
    <ul>
      <li>Сканирование и воспроизведение локальной аудиомедиатеки устройства.</li>
      <li>Фильтрация и навигация: треки, альбомы, папки, плейлисты, избранное, история.</li>
      <li>Поиск и сортировка по названию, исполнителю, длительности и дате добавления.</li>
      <li>Экран воспроизведения с интерактивной виниловой пластинкой и анимированным эквалайзером.</li>
      <li>Управление жестами, таймер сна, тексты песен, регулировка скорости воспроизведения.</li>
      <li>Продвинутые аудионастройки: пропуск тишины, плавное затухание, кроссфейд, стереобаланс, 5-полосный эквалайзер, усиление баса.</li>
      <li>Управление очередью и пользовательскими плейлистами.</li>
      <li>Виджет главного экрана 4×1.</li>
      <li>Экспорт и импорт плейлистов, избранного и настроек в форматы <code>.m3u</code> и <code>.json</code>.</li>
      <li>Полностью офлайн-работа (данные хранятся локально в Room и DataStore).</li>
    </ul>
  </div>

  <div class="card" id="tech">
    <h2>Технологии</h2>
    <ul>
      <li>Kotlin, Jetpack Compose, Material Design 3.</li>
      <li>AndroidX Media3 ExoPlayer (MediaSessionService).</li>
      <li>Room (локальная база данных).</li>
      <li>MVVM (ViewModel, StateFlow, Kotlin Coroutines &amp; Flow).</li>
      <li>DataStore Preferences (настройки).</li>
      <li>Coil (загрузка и кэширование обложек).</li>
      <li>Jetpack Glance (виджет).</li>
    </ul>
  </div>

  <div class="card" id="data">
    <h2>Какую информацию обрабатывает приложение</h2>

    <h3>Данные, хранящиеся только на устройстве</h3>
    <p>Приложение <strong>не передаёт</strong> ваши данные на серверы Разработчика или третьих лиц. Вся информация хранится исключительно локально на вашем устройстве:</p>
    <ul>
      <li><strong>Медиатека:</strong> метаданные аудиофайлов (название, исполнитель, альбом, длительность, пути к файлам), получаемые через <code>MediaStore</code>.</li>
      <li><strong>Пользовательские данные:</strong> плейлисты, избранное, история воспроизведения, очередь.</li>
      <li><strong>Настройки:</strong> тема оформления, акцентный цвет, аудионастройки (эквалайзер, кроссфейд, баланс), состояние таймера сна и чек-листа обучения.</li>
      <li><strong>Кэш:</strong> обложки альбомов и извлечённые динамические акценты.</li>
    </ul>
  </div>

  <div class="card" id="permissions">
    <h2>Разрешения</h2>
    <p>Приложение запрашивает следующие разрешения:</p>
    <ul>
      <li><strong>Доступ к аудиофайлам</strong> (<code>READ_MEDIA_AUDIO</code> на Android 13+, <code>READ_EXTERNAL_STORAGE</code> на более ранних версиях) — для сканирования и воспроизведения локальной музыки.</li>
      <li><strong>Уведомления</strong> (<code>POST_NOTIFICATIONS</code>) — для отображения элементов управления в фоновом режиме.</li>
      <li><strong>Foreground Service</strong> (<code>FOREGROUND_SERVICE_MEDIA_PLAYBACK</code>) — для непрерывного воспроизведения и работы виджета.</li>
    </ul>
    <div class="callout">
      Приложение <strong>не запрашивает</strong> доступ к интернету для работы основного функционала, не получает доступ к контактам, камере, микрофону или геолокации.
    </div>
  </div>

  <div class="card" id="not-collected">
    <h2>Что приложение не делает</h2>
    <ul>
      <li>Не собирает аналитику и не использует трекеры.</li>
      <li>Не передаёт данные на серверы.</li>
      <li>Не показывает рекламу.</li>
      <li>Не регистрирует учётные записи.</li>
      <li>Не передаёт данные третьим лицам.</li>
    </ul>
  </div>

  <div class="card" id="export">
    <h2>Экспорт и резервное копирование</h2>
    <p>Приложение позволяет экспортировать и импортировать плейлисты, избранное и настройки в файлы <code>.m3u</code> и <code>.json</code> с использованием Android Storage Access Framework (SAF). Файлы сохраняются <strong>по выбору пользователя</strong> в доступное ему хранилище. Разработчик не имеет доступа к этим файлам.</p>
  </div>

  <div class="card" id="security">
    <h2>Безопасность данных</h2>
    <p>Все данные хранятся в приватной области приложения и защищены стандартными механизмами безопасности Android (sandbox). Кэш обложек и база данных недоступны другим приложениям без соответствующих разрешений.</p>
  </div>

  <div class="card" id="children">
    <h2>Дети</h2>
    <p>Приложение не предназначено для детей младше 13 лет и не собирает осознанно персональные данные несовершеннолетних.</p>
  </div>

  <div class="card" id="changes">
    <h2>Изменения в Политике конфиденциальности</h2>
    <p>Разработчик может периодически обновлять настоящую Политику. Актуальная версия всегда доступна по адресу публикации. Дата последнего обновления указывается в начале документа. Продолжение использования Приложения после изменений означает согласие с обновлённой Политикой.</p>
  </div>

  <div class="card" id="contacts">
    <h2>Контакты</h2>
    <p>По любым вопросам, связанным с конфиденциальностью:</p>
    <div class="info-grid">
      <div class="info-row"><span class="label">Разработчик</span><span class="value">vitalab</span></div>
      <div class="info-row"><span class="label">Email</span><span class="value"><a href="mailto:vitalab.dev@gmail.com">vitalab.dev@gmail.com</a></span></div>
      <div class="info-row"><span class="label">Приложение</span><span class="value">AuPlayer (auplayer)</span></div>
    </div>
  </div>

  <footer>
    <p>Настоящая Политика составлена в соответствии с принципами минимизации данных и полной офлайн-работы приложения.</p>
    <p>© vitalab · AuPlayer</p>
  </footer>

</div>
</body>
</html>
