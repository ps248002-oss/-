<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>農カレ</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@300;400;500;700&family=Zen+Kaku+Gothic+New:wght@400;700;900&display=swap" rel="stylesheet">
<style>
  :root {
    --soil: #3d2b1f;
    --soil-light: #5c4033;
    --leaf: #4a7c59;
    --leaf-bright: #6abf69;
    --sprout: #a8d5a2;
    --sky: #e8f5e9;
    --sun: #f9a825;
    --cream: #faf6ef;
    --text: #2c1810;
    --text-light: #7a6055;
    --border: #d4c4b0;
    --card: #ffffff;
    --shadow: rgba(61,43,31,0.12);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Noto Sans JP', sans-serif;
    background: var(--cream);
    color: var(--text);
    min-height: 100vh;
  }

  /* ヘッダー */
  header {
    background: var(--soil);
    color: white;
    padding: 0 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 60px;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 12px rgba(0,0,0,0.3);
  }
  .logo {
    font-family: 'Zen Kaku Gothic New', sans-serif;
    font-weight: 900;
    font-size: 1.5rem;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .logo-icon {
    background: var(--leaf-bright);
    width: 36px; height: 36px;
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.1rem;
  }
  .date-display {
    font-size: 0.85rem;
    color: var(--sprout);
    text-align: right;
  }

  /* タブ */
  .tabs {
    display: flex;
    background: var(--soil-light);
    border-bottom: 3px solid var(--leaf);
  }
  .tab {
    flex: 1;
    padding: 12px;
    text-align: center;
    color: var(--sprout);
    font-size: 0.85rem;
    cursor: pointer;
    transition: all 0.2s;
    border: none;
    background: none;
    font-family: 'Noto Sans JP', sans-serif;
    font-weight: 500;
  }
  .tab.active {
    background: var(--cream);
    color: var(--soil);
    font-weight: 700;
    border-radius: 8px 8px 0 0;
  }
  .tab:hover:not(.active) { background: rgba(255,255,255,0.1); }

  /* メインコンテンツ */
  .main { padding: 16px; max-width: 600px; margin: 0 auto; }

  /* パネル */
  .panel { display: none; }
  .panel.active { display: block; }

  /* ====== 記録パネル ====== */
  .record-form {
    background: var(--card);
    border-radius: 16px;
    padding: 20px;
    box-shadow: 0 4px 20px var(--shadow);
    border: 1px solid var(--border);
    margin-bottom: 20px;
  }
  .form-title {
    font-family: 'Zen Kaku Gothic New', sans-serif;
    font-weight: 700;
    font-size: 1.1rem;
    color: var(--soil);
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .form-title::before {
    content: '';
    width: 4px; height: 20px;
    background: var(--leaf);
    border-radius: 2px;
    display: inline-block;
  }

  .form-row { margin-bottom: 14px; }
  label {
    display: block;
    font-size: 0.8rem;
    color: var(--text-light);
    font-weight: 500;
    margin-bottom: 5px;
  }
  input[type="text"], input[type="date"], select, textarea {
    width: 100%;
    padding: 10px 14px;
    border: 1.5px solid var(--border);
    border-radius: 10px;
    font-size: 1rem;
    font-family: 'Noto Sans JP', sans-serif;
    color: var(--text);
    background: var(--sky);
    transition: border-color 0.2s;
    outline: none;
  }
  input:focus, select:focus, textarea:focus {
    border-color: var(--leaf);
    background: white;
  }
  textarea { resize: vertical; min-height: 80px; }

  .form-row-2col {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 14px;
  }

  /* 天気ボタン */
  .weather-btns {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
  }
  .weather-btn {
    padding: 8px 14px;
    border-radius: 20px;
    border: 1.5px solid var(--border);
    background: white;
    cursor: pointer;
    font-size: 1rem;
    transition: all 0.2s;
    font-family: 'Noto Sans JP', sans-serif;
  }
  .weather-btn.selected {
    background: var(--leaf);
    border-color: var(--leaf);
    color: white;
  }

  /* 保存ボタン */
  .btn-save {
    width: 100%;
    padding: 14px;
    background: var(--leaf);
    color: white;
    border: none;
    border-radius: 12px;
    font-size: 1.05rem;
    font-weight: 700;
    font-family: 'Zen Kaku Gothic New', sans-serif;
    cursor: pointer;
    transition: all 0.2s;
    margin-top: 4px;
  }
  .btn-save:hover { background: #3d6b4a; transform: translateY(-1px); }
  .btn-save:active { transform: translateY(0); }

  /* 記録リスト */
  .records-section { }
  .section-label {
    font-size: 0.8rem;
    color: var(--text-light);
    font-weight: 700;
    letter-spacing: 0.05em;
    margin-bottom: 10px;
    padding-left: 4px;
  }

  .record-card {
    background: var(--card);
    border-radius: 14px;
    padding: 16px;
    margin-bottom: 12px;
    box-shadow: 0 2px 10px var(--shadow);
    border: 1px solid var(--border);
    border-left: 4px solid var(--leaf-bright);
    animation: slideIn 0.3s ease;
    position: relative;
  }
  @keyframes slideIn {
    from { opacity: 0; transform: translateY(-10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  .record-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 8px;
  }
  .record-crop {
    font-weight: 700;
    font-size: 1rem;
    color: var(--soil);
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .crop-badge {
    background: var(--leaf);
    color: white;
    padding: 2px 10px;
    border-radius: 12px;
    font-size: 0.75rem;
    font-weight: 700;
  }
  .record-date {
    font-size: 0.78rem;
    color: var(--text-light);
  }
  .record-meta {
    display: flex;
    gap: 12px;
    font-size: 0.8rem;
    color: var(--text-light);
    margin-bottom: 8px;
  }
  .record-meta span { display: flex; align-items: center; gap: 3px; }
  .record-note {
    font-size: 0.88rem;
    color: var(--text);
    line-height: 1.5;
    background: var(--sky);
    padding: 8px 12px;
    border-radius: 8px;
  }
  .btn-delete {
    position: absolute;
    top: 12px;
    right: 12px;
    background: none;
    border: none;
    color: var(--border);
    cursor: pointer;
    font-size: 1rem;
    transition: color 0.2s;
    padding: 2px 6px;
  }
  .btn-delete:hover { color: #e57373; }

  .empty-state {
    text-align: center;
    padding: 40px 20px;
    color: var(--text-light);
  }
  .empty-state .big-icon { font-size: 3rem; margin-bottom: 12px; }
  .empty-state p { font-size: 0.9rem; line-height: 1.6; }

  /* ====== カレンダーパネル ====== */
  .calendar-wrap {
    background: var(--card);
    border-radius: 16px;
    padding: 20px;
    box-shadow: 0 4px 20px var(--shadow);
    border: 1px solid var(--border);
    margin-bottom: 20px;
  }
  .cal-nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 16px;
  }
  .cal-title {
    font-family: 'Zen Kaku Gothic New', sans-serif;
    font-weight: 700;
    font-size: 1.1rem;
    color: var(--soil);
  }
  .cal-btn {
    background: var(--sky);
    border: 1.5px solid var(--border);
    border-radius: 8px;
    width: 36px; height: 36px;
    cursor: pointer;
    font-size: 1rem;
    transition: all 0.2s;
  }
  .cal-btn:hover { background: var(--leaf); color: white; border-color: var(--leaf); }

  .cal-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 4px; }
  .cal-day-name {
    text-align: center;
    font-size: 0.72rem;
    color: var(--text-light);
    font-weight: 700;
    padding: 4px 0 8px;
  }
  .cal-day-name:first-child { color: #e57373; }
  .cal-day-name:last-child { color: #64b5f6; }

  .cal-cell {
    aspect-ratio: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    border-radius: 10px;
    font-size: 0.85rem;
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
    padding: 2px;
  }
  .cal-cell:hover { background: var(--sky); }
  .cal-cell.today {
    background: var(--leaf);
    color: white;
    font-weight: 700;
  }
  .cal-cell.has-record::after {
    content: '';
    width: 5px; height: 5px;
    background: var(--sun);
    border-radius: 50%;
    position: absolute;
    bottom: 3px;
  }
  .cal-cell.today.has-record::after { background: white; }
  .cal-cell.other-month { color: var(--border); }
  .cal-cell.sunday { color: #e57373; }
  .cal-cell.saturday { color: #64b5f6; }
  .cal-cell.today { color: white !important; }

  .cal-records {
    margin-top: 16px;
    border-top: 1px solid var(--border);
    padding-top: 16px;
  }
  .cal-selected-date {
    font-size: 0.85rem;
    color: var(--text-light);
    margin-bottom: 10px;
    font-weight: 500;
  }

  /* ====== まとめパネル ====== */
  .stats-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 20px;
  }
  .stat-card {
    background: var(--card);
    border-radius: 14px;
    padding: 18px;
    box-shadow: 0 2px 10px var(--shadow);
    border: 1px solid var(--border);
    text-align: center;
  }
  .stat-num {
    font-family: 'Zen Kaku Gothic New', sans-serif;
    font-size: 2.2rem;
    font-weight: 900;
    color: var(--leaf);
    line-height: 1;
    margin-bottom: 4px;
  }
  .stat-label { font-size: 0.78rem; color: var(--text-light); }

  .crop-list {
    background: var(--card);
    border-radius: 16px;
    padding: 20px;
    box-shadow: 0 4px 20px var(--shadow);
    border: 1px solid var(--border);
  }
  .crop-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px 0;
    border-bottom: 1px solid var(--sky);
  }
  .crop-item:last-child { border-bottom: none; }
  .crop-name { font-weight: 500; display: flex; align-items: center; gap: 8px; }
  .crop-count {
    background: var(--leaf);
    color: white;
    padding: 2px 12px;
    border-radius: 12px;
    font-size: 0.8rem;
    font-weight: 700;
  }

  /* トースト */
  .toast {
    position: fixed;
    bottom: 24px;
    left: 50%;
    transform: translateX(-50%) translateY(60px);
    background: var(--soil);
    color: white;
    padding: 12px 24px;
    border-radius: 24px;
    font-size: 0.9rem;
    font-weight: 500;
    box-shadow: 0 4px 20px rgba(0,0,0,0.3);
    transition: transform 0.3s ease;
    z-index: 999;
    white-space: nowrap;
  }
  .toast.show { transform: translateX(-50%) translateY(0); }
</style>
</head>
<body>

<header>
  <div class="logo">
    <div class="logo-icon">🌱</div>
    農カレ
  </div>
  <div class="date-display" id="headerDate"></div>
</header>

<div class="tabs">
  <button class="tab active" onclick="switchTab('record')">📝 記録する</button>
  <button class="tab" onclick="switchTab('calendar')">📅 カレンダー</button>
  <button class="tab" onclick="switchTab('summary')">📊 まとめ</button>
</div>

<div class="main">

  <!-- 記録パネル -->
  <div class="panel active" id="panel-record">
    <div class="record-form">
      <div class="form-title">今日の畑を記録</div>

      <div class="form-row-2col">
        <div class="form-row" style="margin-bottom:0">
          <label>📅 日付</label>
          <input type="date" id="inp-date">
        </div>
        <div class="form-row" style="margin-bottom:0">
          <label>🌿 作物名</label>
          <input type="text" id="inp-crop" placeholder="例：トマト">
        </div>
      </div>

      <div class="form-row" style="margin-top:14px">
        <label>🌤 天気</label>
        <div class="weather-btns">
          <button class="weather-btn" onclick="selectWeather(this,'☀️ 晴れ')">☀️ 晴れ</button>
          <button class="weather-btn" onclick="selectWeather(this,'⛅ 曇り')">⛅ 曇り</button>
          <button class="weather-btn" onclick="selectWeather(this,'🌧 雨')">🌧 雨</button>
          <button class="weather-btn" onclick="selectWeather(this,'❄️ 雪')">❄️ 雪</button>
        </div>
      </div>

      <div class="form-row-2col">
        <div class="form-row" style="margin-bottom:0">
          <label>🌡 気温 (°C)</label>
          <input type="text" id="inp-temp" placeholder="例：22">
        </div>
        <div class="form-row" style="margin-bottom:0">
          <label>🔧 作業内容</label>
          <select id="inp-work">
            <option value="">選択...</option>
            <option>水やり</option>
            <option>肥料</option>
            <option>種まき</option>
            <option>苗植え</option>
            <option>収穫</option>
            <option>除草</option>
            <option>消毒・農薬</option>
            <option>剪定</option>
            <option>その他</option>
          </select>
        </div>
      </div>

      <div class="form-row" style="margin-top:14px">
        <label>📝 メモ（気づいたこと・状態など）</label>
        <textarea id="inp-note" placeholder="例：葉っぱが少し黄色くなってきた。水やりを増やしてみる。"></textarea>
      </div>

      <button class="btn-save" onclick="saveRecord()">✅ 保存する</button>
    </div>

    <div class="records-section">
      <div class="section-label">最近の記録</div>
      <div id="record-list"></div>
    </div>
  </div>

  <!-- カレンダーパネル -->
  <div class="panel" id="panel-calendar">
    <div class="calendar-wrap">
      <div class="cal-nav">
        <button class="cal-btn" onclick="changeMonth(-1)">◀</button>
        <div class="cal-title" id="cal-title"></div>
        <button class="cal-btn" onclick="changeMonth(1)">▶</button>
      </div>
      <div class="cal-grid" id="cal-grid"></div>
      <div class="cal-records" id="cal-records">
        <div class="cal-selected-date" id="cal-selected-label">日付をタップすると記録を確認できます</div>
        <div id="cal-day-records"></div>
      </div>
    </div>
  </div>

  <!-- まとめパネル -->
  <div class="panel" id="panel-summary">
    <div class="stats-grid">
      <div class="stat-card">
        <div class="stat-num" id="stat-total">0</div>
        <div class="stat-label">総記録数</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" id="stat-crops">0</div>
        <div class="stat-label">育てた作物の種類</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" id="stat-this-month">0</div>
        <div class="stat-label">今月の記録</div>
      </div>
      <div class="stat-card">
        <div class="stat-num" id="stat-streak">0</div>
        <div class="stat-label">連続記録日数</div>
      </div>
    </div>
    <div class="crop-list">
      <div class="form-title">作物別の記録数</div>
      <div id="crop-list-items">
        <div class="empty-state"><div class="big-icon">🌱</div><p>まだ記録がありません</p></div>
      </div>
    </div>
  </div>

</div>

<div class="toast" id="toast"></div>

<script>
  // ===== データ管理 =====
  let records = JSON.parse(localStorage.getItem('nocare_records') || '[]');
  let selectedWeather = '';
  let calYear, calMonth;

  // 今日の日付
  const today = new Date();
  const pad = n => String(n).padStart(2, '0');
  const todayStr = `${today.getFullYear()}-${pad(today.getMonth()+1)}-${pad(today.getDate())}`;

  // ヘッダー日付
  const weekdays = ['日','月','火','水','木','金','土'];
  document.getElementById('headerDate').textContent =
    `${today.getFullYear()}年${today.getMonth()+1}月${today.getDate()}日（${weekdays[today.getDay()]}）`;

  // 初期値
  document.getElementById('inp-date').value = todayStr;
  calYear = today.getFullYear();
  calMonth = today.getMonth();

  // ===== タブ切り替え =====
  function switchTab(name) {
    document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
    document.getElementById('panel-' + name).classList.add('active');
    event.target.classList.add('active');
    if (name === 'calendar') renderCalendar();
    if (name === 'summary') renderSummary();
  }

  // ===== 天気選択 =====
  function selectWeather(btn, val) {
    document.querySelectorAll('.weather-btn').forEach(b => b.classList.remove('selected'));
    btn.classList.add('selected');
    selectedWeather = val;
  }

  // ===== 保存 =====
  function saveRecord() {
    const date = document.getElementById('inp-date').value;
    const crop = document.getElementById('inp-crop').value.trim();
    const temp = document.getElementById('inp-temp').value.trim();
    const work = document.getElementById('inp-work').value;
    const note = document.getElementById('inp-note').value.trim();

    if (!date) { showToast('📅 日付を入力してください'); return; }
    if (!crop) { showToast('🌿 作物名を入力してください'); return; }

    const rec = { id: Date.now(), date, crop, weather: selectedWeather, temp, work, note };
    records.unshift(rec);
    localStorage.setItem('nocare_records', JSON.stringify(records));

    // リセット
    document.getElementById('inp-crop').value = '';
    document.getElementById('inp-temp').value = '';
    document.getElementById('inp-work').value = '';
    document.getElementById('inp-note').value = '';
    document.querySelectorAll('.weather-btn').forEach(b => b.classList.remove('selected'));
    selectedWeather = '';
    document.getElementById('inp-date').value = todayStr;

    renderRecordList();
    showToast('✅ 記録しました！');
  }

  // ===== 削除 =====
  function deleteRecord(id) {
    records = records.filter(r => r.id !== id);
    localStorage.setItem('nocare_records', JSON.stringify(records));
    renderRecordList();
    showToast('🗑 削除しました');
  }

  // ===== 記録リスト表示 =====
  function renderRecordList(list, containerId) {
    const target = list || records;
    const el = document.getElementById(containerId || 'record-list');
    if (target.length === 0) {
      el.innerHTML = `<div class="empty-state"><div class="big-icon">🌱</div><p>まだ記録がありません<br>上のフォームから記録してみましょう！</p></div>`;
      return;
    }
    el.innerHTML = target.map(r => `
      <div class="record-card">
        <button class="btn-delete" onclick="deleteRecord(${r.id})">✕</button>
        <div class="record-header">
          <div class="record-crop">
            <span class="crop-badge">${r.crop}</span>
            ${r.work ? `<span style="font-size:0.8rem;color:var(--text-light)">${r.work}</span>` : ''}
          </div>
          <div class="record-date">${r.date}</div>
        </div>
        <div class="record-meta">
          ${r.weather ? `<span>${r.weather}</span>` : ''}
          ${r.temp ? `<span>🌡 ${r.temp}°C</span>` : ''}
        </div>
        ${r.note ? `<div class="record-note">${r.note.replace(/\n/g,'<br>')}</div>` : ''}
      </div>
    `).join('');
  }

  // ===== カレンダー =====
  function renderCalendar() {
    const monthNames = ['1月','2月','3月','4月','5月','6月','7月','8月','9月','10月','11月','12月'];
    document.getElementById('cal-title').textContent = `${calYear}年 ${monthNames[calMonth]}`;

    const grid = document.getElementById('cal-grid');
    grid.innerHTML = '';

    // 曜日ヘッダー
    ['日','月','火','水','木','金','土'].forEach(d => {
      const el = document.createElement('div');
      el.className = 'cal-day-name';
      el.textContent = d;
      grid.appendChild(el);
    });

    const first = new Date(calYear, calMonth, 1);
    const last = new Date(calYear, calMonth + 1, 0);
    const startDay = first.getDay();

    // 前月の日
    const prevLast = new Date(calYear, calMonth, 0).getDate();
    for (let i = startDay - 1; i >= 0; i--) {
      const el = document.createElement('div');
      el.className = 'cal-cell other-month';
      el.textContent = prevLast - i;
      grid.appendChild(el);
    }

    // 今月の日
    for (let d = 1; d <= last.getDate(); d++) {
      const dateStr = `${calYear}-${pad(calMonth+1)}-${pad(d)}`;
      const hasRec = records.some(r => r.date === dateStr);
      const isToday = dateStr === todayStr;
      const dayOfWeek = new Date(calYear, calMonth, d).getDay();

      const el = document.createElement('div');
      el.className = 'cal-cell' +
        (isToday ? ' today' : '') +
        (hasRec ? ' has-record' : '') +
        (!isToday && dayOfWeek === 0 ? ' sunday' : '') +
        (!isToday && dayOfWeek === 6 ? ' saturday' : '');
      el.textContent = d;
      el.onclick = () => showDayRecords(dateStr, d);
      grid.appendChild(el);
    }
  }

  function changeMonth(dir) {
    calMonth += dir;
    if (calMonth > 11) { calMonth = 0; calYear++; }
    if (calMonth < 0) { calMonth = 11; calYear--; }
    renderCalendar();
  }

  function showDayRecords(dateStr, d) {
    const dayRecs = records.filter(r => r.date === dateStr);
    document.getElementById('cal-selected-label').textContent =
      `${calYear}年${calMonth+1}月${d}日の記録 (${dayRecs.length}件)`;
    renderRecordList(dayRecs, 'cal-day-records');
  }

  // ===== まとめ =====
  function renderSummary() {
    document.getElementById('stat-total').textContent = records.length;

    const crops = [...new Set(records.map(r => r.crop))];
    document.getElementById('stat-crops').textContent = crops.length;

    const thisMonth = `${today.getFullYear()}-${pad(today.getMonth()+1)}`;
    const monthRecs = records.filter(r => r.date.startsWith(thisMonth));
    document.getElementById('stat-this-month').textContent = monthRecs.length;

    // 連続記録日数（簡易）
    const dates = [...new Set(records.map(r => r.date))].sort().reverse();
    let streak = 0;
    let cur = new Date(today);
    for (const d of dates) {
      const curStr = `${cur.getFullYear()}-${pad(cur.getMonth()+1)}-${pad(cur.getDate())}`;
      if (d === curStr) { streak++; cur.setDate(cur.getDate()-1); }
      else break;
    }
    document.getElementById('stat-streak').textContent = streak;

    // 作物別
    const cropCount = {};
    records.forEach(r => { cropCount[r.crop] = (cropCount[r.crop]||0) + 1; });
    const sorted = Object.entries(cropCount).sort((a,b) => b[1]-a[1]);
    const cropIcons = ['🥬','🍅','🥒','🌽','🍆','🥕','🧅','🌿','🫑','🍓'];

    const el = document.getElementById('crop-list-items');
    if (sorted.length === 0) {
      el.innerHTML = `<div class="empty-state"><div class="big-icon">🌱</div><p>まだ記録がありません</p></div>`;
    } else {
      el.innerHTML = sorted.map(([crop, cnt], i) => `
        <div class="crop-item">
          <div class="crop-name">${cropIcons[i%cropIcons.length]} ${crop}</div>
          <div class="crop-count">${cnt}回</div>
        </div>
      `).join('');
    }
  }

  // ===== トースト =====
  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    setTimeout(() => t.classList.remove('show'), 2500);
  }

  // 初期表示
  renderRecordList();
</script>
</body>
</html>
