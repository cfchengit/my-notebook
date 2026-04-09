<template>
  <div class="record-item">
    <span class="record-category">{{ record.category }}</span>
    <span class="record-note">{{ record.note }}</span>
    <span class="record-amount">- ${{ record.amount }}</span>
    <button class="delete-btn" @click="$emit('delete', record.id)">
      刪除
    </button>
  </div>
</template>

<script setup>
// defineProps：宣告這個元件會接收哪些資料
defineProps({
  record: {
    type: Object,
    required: true
  }
})

// defineEmits：宣告這個元件會發出哪些事件
defineEmits(['delete'])
</script>

<style scoped>
.record-item {
  display: flex;
  align-items: center;
  gap: 12px;
  background: white;
  padding: 12px 16px;
  margin-bottom: 8px;
  border-radius: 8px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.08);
}
.record-category {
  background: #e8f4fd;
  color: #1a5ea8;
  padding: 2px 10px;
  border-radius: 99px;
  font-size: 13px;
  white-space: nowrap;
}
.record-note {
  flex: 1;
  color: #444;
}
.record-amount {
  color: #c84b2f;
  font-weight: bold;
  white-space: nowrap;
}
.delete-btn {
  padding: 4px 10px;
  background: #fee;
  color: #c84b2f;
  border: 1px solid #fcc;
  border-radius: 6px;
  cursor: pointer;
  font-size: 13px;
}
.delete-btn:hover {
  background: #c84b2f;
  color: white;
}
</style>
