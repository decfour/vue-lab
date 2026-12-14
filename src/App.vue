<script setup>
import { ref } from 'vue';

const count = ref(10);

function increase() {
    count.value++;
}

function decrease() {
  if (count.value > 0) {
    count.value--;
  }
}

function reset() {
    count.value = 10;
}
</script>

<template>
  <div class = "title">
    <h1>감자 재고 관리 시스템</h1>
  </div>
  <div class = "counter">
    <p>현재 재고: {{ count }}개</p>
  </div>
  <div class = "button-group">
    <button @click="increase">증가</button>
    <button @click="decrease">감소</button>
    <button @click="reset">초기화</button>
  </div>
</template>

<style scoped>
h1 {
    color: blue;
}

.button-group {
  display: flex;
  gap: 10px;
}
</style>