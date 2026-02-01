<script setup>
import { ref, computed } from "vue";

const count = ref(0);
const step = ref(1);


const min = ref(0);
const max = ref(100);


const prevCount = ref(null); 

function clamp(n) {
  return Math.min(max.value, Math.max(min.value, n));
}

function storePrev() {
  prevCount.value = count.value;
}

function increment() {
  storePrev();
  count.value = clamp(count.value + step.value);
}

function decrement() {
  storePrev();
  count.value = clamp(count.value - step.value);
}

function reset() {
  storePrev();
  count.value = clamp(0);
}

function undo() {
  if (prevCount.value === null) return;
  const temp = count.value;
  count.value = clamp(prevCount.value);
  prevCount.value = temp; // จะให้ undo ได้ต่อเนื่องแบบสลับไปมา (optional แต่ใช้งานดี)
}

// ✅ Disable Decrease when count === 0 (ตามโจทย์)
const canDecrease = computed(() => count.value > 0);

// ✅ Disable Undo when nothing to undo
const canUndo = computed(() => prevCount.value !== null);
</script>

<template>
  <div class="card">
    <h1>Counter App</h1>
    <p class="subtitle">Click Buttons to change the number</p>

    <div class="count">{{ count }}</div>

    <div class="row">
      <button class="btn inc" @click="increment">+ Increase</button>
      <!-- ✅ Disable when count === 0 -->
      <button class="btn dec" @click="decrement" :disabled="!canDecrease">
        - Decrease
      </button>
    </div>

    <div class="row">
      <button class="btn reset" @click="reset">Reset</button>
      <!-- ✅ Undo -->
      <button class="btn undo" @click="undo" :disabled="!canUndo">Undo</button>
    </div>

    <!-- ✅ Step input in a contained area -->
    <div class="hint">
      <span>Step:</span>
      <input type="number" min="1" v-model.number="step" />
    </div>

    <!-- (ถ้าต้องการโชว์ min/max ให้ผู้ใช้เห็น) -->
    <div class="limits">
      <span>Min: {{ min }}</span>
      <span>Max: {{ max }}</span>
    </div>
  </div>
</template>

<style scoped>
.card {
  max-width: 420px;
  margin: 48px auto;
  background: white;
  border-radius: 16px;
  padding: 24px;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-direction: column;
  gap: 14px; /* ✅ spacing รวม */
}

h1 {
  margin: 0;
  text-align: center;
  font-size: 36px;
  font-weight: 700;

  background: linear-gradient(90deg, #ff7a18, #ffb347);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.subtitle {
  margin: 0;
  text-align: center;
  opacity: 0.7;
}

.count {
  text-align: center;
  font-size: 56px;
  font-weight: 700;
  padding: 12px 0;
  border-radius: 12px;
  background: #f6f7fb; /* ✅ ให้ดูอยู่ใน card */
}

.row {
  display: flex;
  gap: 12px;
}

.btn {
  flex: 1; /* ✅ ปุ่มกว้างเท่ากัน */
  padding: 12px 14px;
  border: none;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
}

.inc {
  background: #2ecc71;
  color: white;
}

.dec {
  background: #e74c3c;
  color: white;
}

.reset {
  background: #34495e;
  color: white;
}

.undo {
  background: #f39c12;
  color: white;
}

.btn:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.hint {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px;
  border-radius: 12px;
  background: #f6f7fb; /* ✅ ให้ input อยู่ในกล่อง */
}

.hint input {
  width: 120px;
  padding: 10px 12px;
  border-radius: 10px;
  border: 1px solid #d8dbe6;
  outline: none;
  font-size: 14px;
}

.limits {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  opacity: 0.6;
}
</style>
