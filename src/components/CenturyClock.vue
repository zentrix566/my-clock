<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

// The century the dial currently represents. Defaults to the century the
// current local year falls into (e.g. 2026 → 2000-2099).
const now = ref(new Date())

let timer = null
onMounted(() => {
  timer = setInterval(() => {
    now.value = new Date()
  }, 1000 / 30) // 30 fps so the second hand sweeps smoothly
})
onBeforeUnmount(() => {
  if (timer) clearInterval(timer)
})

// --- century math ---------------------------------------------------------
const centuryStart = computed(() => Math.floor(now.value.getFullYear() / 100) * 100)
const centuryEnd = computed(() => centuryStart.value + 99)

// Fractional year-of-century in [0, 100). Smoothly interpolated through the
// year so the long hand creeps continuously, not in 1-year jumps.
const yearFraction = computed(() => {
  const d = now.value
  const y = d.getFullYear()
  const startOfYear = new Date(y, 0, 1).getTime()
  const startOfNext = new Date(y + 1, 0, 1).getTime()
  const within = (d.getTime() - startOfYear) / (startOfNext - startOfYear)
  return ((y - centuryStart.value) + within) % 100
})

// --- hand angles (degrees, 0 = up) ----------------------------------------
const yearAngle = computed(() => (yearFraction.value / 100) * 360)

const secondAngle = computed(() => {
  const d = now.value
  return ((d.getSeconds() + d.getMilliseconds() / 1000) / 60) * 360
})
const minuteAngle = computed(() => {
  const d = now.value
  return ((d.getMinutes() + d.getSeconds() / 60) / 60) * 360
})
const hourAngle = computed(() => {
  const d = now.value
  return (((d.getHours() % 12) + d.getMinutes() / 60) / 12) * 360
})

// --- ticks ----------------------------------------------------------------
// 100 outer year ticks, every 10th is bold and labelled.
const yearTicks = Array.from({ length: 100 }, (_, i) => i)

// 12 inner hour ticks for the inner h/m/s sub-dial.
const hourTicks = Array.from({ length: 12 }, (_, i) => i)

// --- digital readout ------------------------------------------------------
const pad = (n, w = 2) => String(n).padStart(w, '0')
const digital = computed(() => {
  const d = now.value
  return `${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`
})
const dateLine = computed(() => {
  const d = now.value
  return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())}`
})
const yearReadout = computed(() => {
  const y = now.value.getFullYear()
  return `第 ${y - centuryStart.value + 1} 年 / 100`
})
</script>

<template>
  <div class="clock-wrap">
    <svg viewBox="-200 -200 400 400" class="clock" role="img" aria-label="century clock">
      <!-- outer ring -->
      <circle r="190" class="ring outer" />
      <circle r="178" class="ring inner-outer" />

      <!-- year ticks (100) -->
      <g class="year-ticks">
        <g v-for="i in yearTicks" :key="`yt-${i}`" :transform="`rotate(${(i / 100) * 360})`">
          <line
            :class="['tick', i % 10 === 0 ? 'major' : i % 5 === 0 ? 'mid' : 'minor']"
            x1="0"
            :y1="-190"
            x2="0"
            :y2="i % 10 === 0 ? -170 : i % 5 === 0 ? -176 : -180"
          />
        </g>
        <!-- year labels every 10 -->
        <g v-for="i in yearTicks.filter((n) => n % 10 === 0)" :key="`yl-${i}`">
          <text
            :x="Math.sin((i / 100) * 2 * Math.PI) * 156"
            :y="-Math.cos((i / 100) * 2 * Math.PI) * 156 + 5"
            class="year-label"
            text-anchor="middle"
          >
            {{ centuryStart + i }}
          </text>
        </g>
      </g>

      <!-- inner sub-dial border -->
      <circle r="92" class="sub-dial" />

      <!-- hour ticks for inner dial -->
      <g class="hour-ticks">
        <g v-for="i in hourTicks" :key="`ht-${i}`" :transform="`rotate(${(i / 12) * 360})`">
          <line class="tick hour" x1="0" y1="-90" x2="0" y2="-80" />
        </g>
        <text
          v-for="i in hourTicks"
          :key="`hl-${i}`"
          :x="Math.sin((i / 12) * 2 * Math.PI) * 70"
          :y="-Math.cos((i / 12) * 2 * Math.PI) * 70 + 4"
          class="hour-label"
          text-anchor="middle"
        >
          {{ i === 0 ? 12 : i }}
        </text>
      </g>

      <!-- year hand (long, sweeps the century) -->
      <g :transform="`rotate(${yearAngle})`" class="hand year-hand">
        <line x1="0" y1="20" x2="0" y2="-168" />
        <polygon points="0,-176 -5,-160 5,-160" />
      </g>

      <!-- inner h/m/s hands -->
      <g :transform="`rotate(${hourAngle})`" class="hand hour-hand">
        <line x1="0" y1="10" x2="0" y2="-55" />
      </g>
      <g :transform="`rotate(${minuteAngle})`" class="hand minute-hand">
        <line x1="0" y1="14" x2="0" y2="-78" />
      </g>
      <g :transform="`rotate(${secondAngle})`" class="hand second-hand">
        <line x1="0" y1="22" x2="0" y2="-86" />
      </g>

      <!-- center cap -->
      <circle r="6" class="cap" />
      <circle r="2" class="cap-dot" />

      <!-- century label -->
      <text x="0" y="-115" class="century-label" text-anchor="middle">
        {{ centuryStart }} – {{ centuryEnd }}
      </text>
    </svg>

    <div class="digital">
      <div class="time">{{ digital }}</div>
      <div class="date">{{ dateLine }}</div>
      <div class="year-of-century">{{ yearReadout }}</div>
    </div>
  </div>
</template>

<style scoped>
.clock-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 18px;
}

.clock {
  width: min(80vw, 520px);
  height: min(80vw, 520px);
  filter: drop-shadow(0 12px 40px rgba(80, 110, 200, 0.25));
}

.ring {
  fill: #0f1626;
  stroke: #2b3a5c;
  stroke-width: 1.2;
}
.ring.outer {
  fill: url(#none);
  fill: radial-gradient(circle, #131a2c 0%, #0a0f1c 100%); /* fallback */
}
.ring.inner-outer {
  fill: none;
  stroke: #1f2a44;
}

.sub-dial {
  fill: #0a1120;
  stroke: #2b3a5c;
  stroke-width: 1;
}

.tick {
  stroke: #5b6a8a;
  stroke-width: 1;
}
.tick.minor {
  stroke: #3a4763;
}
.tick.mid {
  stroke: #6a7ba0;
  stroke-width: 1.4;
}
.tick.major {
  stroke: #c7d2fe;
  stroke-width: 2;
}
.tick.hour {
  stroke: #8fa1c7;
  stroke-width: 1.4;
}

.year-label {
  fill: #cbd5e1;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.05em;
}

.hour-label {
  fill: #94a3b8;
  font-size: 11px;
}

.century-label {
  fill: #64748b;
  font-size: 12px;
  letter-spacing: 0.25em;
}

/* hands */
.hand line {
  stroke-linecap: round;
}
.year-hand line {
  stroke: #facc15;
  stroke-width: 3;
}
.year-hand polygon {
  fill: #facc15;
}
.hour-hand line {
  stroke: #e2e8f0;
  stroke-width: 4;
}
.minute-hand line {
  stroke: #e2e8f0;
  stroke-width: 2.6;
}
.second-hand line {
  stroke: #f43f5e;
  stroke-width: 1.4;
}

.cap {
  fill: #0b1220;
  stroke: #f43f5e;
  stroke-width: 1.5;
}
.cap-dot {
  fill: #f43f5e;
}

/* digital readout */
.digital {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  font-variant-numeric: tabular-nums;
}
.digital .time {
  font-size: 26px;
  letter-spacing: 0.2em;
  color: #f8fafc;
}
.digital .date {
  font-size: 13px;
  color: #94a3b8;
  letter-spacing: 0.15em;
}
.digital .year-of-century {
  font-size: 12px;
  color: #facc15;
  letter-spacing: 0.1em;
}
</style>
