<template>
  <div class="app">
    <h1>💰 我的記帳本</h1>

    <!-- 統計區 -->
    <div class="summary">
      <div class="summary-card">
        <p class="summary-label">本月支出</p>
        <p class="summary-amount">$ {{ totalAmount }}</p>
      </div>
      <div class="summary-card">
        <p class="summary-label">記錄筆數</p>
        <p class="summary-amount">{{ records.length }} 筆</p>
      </div>
    </div>

    <!-- 新增表單 -->
    <div class="form">
      <select v-model="newCategory">
        <option value="">選擇類別</option>
        <option value="飲食">🍜 飲食</option>
        <option value="交通">🚌 交通</option>
        <option value="購物">🛍️ 購物</option>
        <option value="娛樂">🎬 娛樂</option>
        <option value="其他">📦 其他</option>
      </select>
      <input v-model="newNote"   placeholder="說明（例：午餐便當）" />
      <input v-model="newAmount" placeholder="金額" type="number" />
      <button @click="addRecord">新增</button>
    </div>

    <!-- 錯誤提示 -->
    <p v-if="errorMsg" class="error">⚠️ {{ errorMsg }}</p>

    <!-- 記錄列表：使用 RecordItem 元件 -->
    <p v-if="records.length === 0" class="empty-hint">
      還沒有記錄，新增第一筆吧！
    </p>
    <RecordItem
      v-for="record in records"
      :key="record.id"
      :record="record"
      @delete="deleteRecord"
    />
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import RecordItem from './components/RecordItem.vue'

// ── 資料 ──────────────────────────────────
const records    = ref([])      // 所有記帳記錄
const newCategory = ref('')     // 新增表單：類別
const newNote    = ref('')      // 新增表單：說明
const newAmount  = ref('')      // 新增表單：金額
const errorMsg   = ref('')      // 錯誤訊息
let   nextId     = 1            // 自動遞增的 id

// ── 計算屬性 ──────────────────────────────
const totalAmount = computed(() =>
  records.value.reduce((sum, r) => sum + r.amount, 0)
)

// ── 函式 ──────────────────────────────────
function addRecord() {
  // 清除舊錯誤
  errorMsg.value = ''

  // 驗證輸入
  if (!newCategory.value) {
    errorMsg.value = '請選擇類別'
    return
  }
  if (!newNote.value.trim()) {
    errorMsg.value = '請填寫說明'
    return
  }
  if (!newAmount.value || Number(newAmount.value) <= 0) {
    errorMsg.value = '請填寫正確的金額'
    return
  }

  // 新增一筆記錄
  records.value.push({
    id:       nextId++,
    category: newCategory.value,
    note:     newNote.value.trim(),
    amount:   Number(newAmount.value),
  })

  // 清空表單
  newCategory.value = ''
  newNote.value     = ''
  newAmount.value   = ''
}

function deleteRecord(id) {
  records.value = records.value.filter(r => r.id !== id)
}
</script>

<style>
/* 全域樣式（沒有 scoped）*/
* { box-sizing: border-box; margin: 0; padding: 0; }
body {
  font-family: sans-serif;
  background: #f0f4f8;
  min-height: 100vh;
}
</style>

<style scoped>
.app {
  max-width: 560px;
  margin: 0 auto;
  padding: 24px 20px;
}
h1 {
  font-size: 24px;
  color: #2a1f14;
  margin-bottom: 20px;
  text-align: center;
}

/* 統計卡片 */
.summary {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 20px;
}
.summary-card {
  background: white;
  border-radius: 10px;
  padding: 16px;
  text-align: center;
  box-shadow: 0 1px 4px rgba(0,0,0,0.08);
}
.summary-label  { font-size: 13px; color: #888; margin-bottom: 6px; }
.summary-amount { font-size: 22px; font-weight: bold; color: #2a1f14; }

/* 新增表單 */
.form {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}
.form select,
.form input {
  padding: 9px 12px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 14px;
  color: white; /* 將文字顏色設定為白色 */
  background: #2a1f14; /* 將背景顏色設定為深色 */
}
.form select { flex: 0 0 auto; }
.form input[placeholder="說明（例：午餐便當）"] { flex: 1; min-width: 120px; }
.form input[type="number"] { width: 90px; }
.form button {
  padding: 9px 18px;
  background: #2a7ae2;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 14px;
  white-space: nowrap;
}
.form button:hover { background: #1a5ea8; }

/* 訊息 */
.error      { color: #c84b2f; font-size: 13px; margin-bottom: 10px; }
.empty-hint { color: #aaa; text-align: center; padding: 32px 0; font-size: 15px; }
</style>
