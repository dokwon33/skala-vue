<script setup>
const props = defineProps({
  city: {
    type: Object,
    required: true,
  },
  active: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['select-card', 'click-detail'])

const statusIcon = {
  맑음: '☀️',
  비: '🌧️',
  구름: '☁️',
}

const onSelect = () => {
  emit('select-card', props.city)
}

const onDetail = () => {
  emit('click-detail', props.city)
}
</script>

<template>
  <div
    class="weather-card"
    :class="{ active: active, hot: city.temp >= 25 }"
    @click="onSelect"
  >
    <div class="card-top">
      <h3>{{ city.name }}</h3>
      <span class="icon">{{ statusIcon[city.status] }}</span>
    </div>

    <p class="temp">{{ city.temp }}<span class="deg">°C</span></p>
    <p class="status-text">{{ city.status }}</p>

    <span class="badge" :class="city.temp >= 25 ? 'badge-hot' : 'badge-cool'">
      <template v-if="city.temp >= 25">🔥 더움 (25도 이상)</template>
      <template v-else>❄️ 선선함 (25도 미만)</template>
    </span>

    <button class="detail-btn" @click.stop="onDetail">상세보기</button>
  </div>
</template>

<style scoped>
.weather-card {
  position: relative;
  border: 1px solid #e5e7eb;
  border-radius: 16px;
  padding: 20px;
  background: #ffffff;
  cursor: pointer;
  transition: transform 0.18s ease, box-shadow 0.18s ease, border-color 0.18s ease;
}

.weather-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(15, 23, 42, 0.08);
  border-color: #d1d5db;
}

.weather-card.active {
  border-color: #6366f1;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.14);
}

.card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12px;
}

.card-top h3 {
  margin: 0;
  font-size: 17px;
  font-weight: 700;
}

.icon {
  font-size: 22px;
}

.temp {
  margin: 0;
  font-size: 32px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: -1px;
}

.deg {
  font-size: 16px;
  font-weight: 500;
  color: #9ca3af;
  margin-left: 2px;
}

.status-text {
  margin: 4px 0 14px;
  font-size: 13px;
  color: #6b7280;
}

.badge {
  display: inline-block;
  font-size: 11px;
  font-weight: 600;
  padding: 5px 10px;
  border-radius: 999px;
  margin-bottom: 14px;
}

.badge-hot {
  background: #fff1f0;
  color: #e4572e;
}

.badge-cool {
  background: #eff8ff;
  color: #2b7fd1;
}

.detail-btn {
  display: block;
  width: 100%;
  padding: 9px 0;
  border: none;
  border-radius: 10px;
  background: #1f2933;
  color: #fff;
  font-size: 13px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.18s ease;
}

.detail-btn:hover {
  background: #374151;
}
</style>
