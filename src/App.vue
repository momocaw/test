<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const count = ref(0);
let timer = null;

const startTimer = () => {
  if (timer) clearInterval(timer); 
  timer = setInterval(() => {
    count.value++;
  }, 1000);
};

const stopTimer = () => {
  if (timer) {
    clearInterval(timer);
    timer = null;
  }
};

const resetTimer = () => {
  stopTimer();
  count.value = 0;
};

onMounted(() => {
  startTimer();
});

onUnmounted(() => {
  stopTimer();
});
</script>

<template>
  <div class="timer-container">
    <h1>计时器</h1>
    <p class="time-display">{{ count }} 秒</p>
    <div class="buttons">
      <button @click="startTimer">启动</button>
      <button @click="stopTimer">暂停</button>
      <button @click="resetTimer">重置</button>
    </div>
  </div>
</template>

<style scoped>
.timer-container {
  font-family: Arial, sans-serif;
  text-align: center;
  margin-top: 50px;
  background-color: #f0f0f0;
  padding: 30px;
  border-radius: 10px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  max-width: 400px;
  margin-left: auto;
  margin-right: auto;
}

h1 {
  color: #333;
  margin-bottom: 20px;
}

.time-display {
  font-size: 3em;
  font-weight: bold;
  color: #007bff;
  margin-bottom: 30px;
}

.buttons button {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 12px 25px;
  margin: 0 10px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 1em;
  transition: background-color 0.3s ease;
}

.buttons button:hover {
  background-color: #0056b3;
}

.buttons button:active {
  background-color: #004085;
}
</style>
