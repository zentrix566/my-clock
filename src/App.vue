<script setup>
import CenturyClock from './components/CenturyClock.vue'
</script>

<template>
  <main class="app">
    <header class="title">
      <h1>百年时钟</h1>
      <p>一圈 = 一百年 · 一格 = 一年</p>
    </header>
    <CenturyClock />
    <footer class="hint">
      外圈刻度按年划分（共 100 格），黄色长针指示当前所处的年份；内层为常规时分秒。
    </footer>
  </main>
</template>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 32px 16px;
  gap: 24px;
}

.title {
  text-align: center;
}

.title h1 {
  margin: 0;
  font-size: clamp(28px, 4vw, 40px);
  letter-spacing: 0.18em;
  background: linear-gradient(135deg, #fde68a, #fb923c, #f43f5e);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.title p {
  margin: 8px 0 0;
  color: #94a3b8;
  letter-spacing: 0.1em;
}

.hint {
  max-width: 480px;
  text-align: center;
  color: #64748b;
  font-size: 13px;
  line-height: 1.7;
}
</style>
