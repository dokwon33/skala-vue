<script setup>
import { ref, computed, watch, watchEffect } from 'vue'

const weatherList = ref([
  { id: 'city_01', name: '서울', temp: 28, status: '맑음' },
  { id: 'city_02', name: '수원', temp: 24, status: '비' },
  { id: 'city_03', name: '부산', temp: 26, status: '구름' },
])

const statusIcon = {
  맑음: '☀️',
  비: '🌧️',
  구름: '☁️',
}

const searchQuery = ref('')
const selectedCityInfo = ref(null)
const statusMessage = ref('')

// 검색 도시 (computed): searchQuery가 비어 있으면 원본 리스트, 아니면 이름이 포함된 항목만 필터링
const filteredWeatherList = computed(() => {
  if (!searchQuery.value.trim()) return weatherList.value
  return weatherList.value.filter((city) => city.name.includes(searchQuery.value.trim()))
})

const onSearchInput = (e) => {
  searchQuery.value = e.target.value
}

const selectCity = (city) => {
  selectedCityInfo.value = city
}

const showDetail = (cityName, status) => {
  window.alert(`${cityName}의 현재 날씨는 [${status}] 상태입니다.`)
}

// selectedCityInfo 감시: 상태바 문구가 바뀔 때마다 콘솔로그 출력
watch(selectedCityInfo, (newCity) => {
  if (!newCity) return
  statusMessage.value = `${newCity.name}이 선택되었습니다.`
  console.log('[watch] 상태바 문구 변경:', statusMessage.value)
})

// searchQuery 감시: 타이핑할 때마다 변하는 검색어를 콘솔로그로 추적
watchEffect(() => {
  console.log('[watchEffect] 검색어:', searchQuery.value)
})
</script>

<template>
  <div class="weather-mockup">
    <header class="header">
      <h2>오늘의 날씨</h2>
      <p class="subtitle">도시를 검색하고 카드를 눌러 상세 날씨를 확인해보세요</p>
    </header>

    <div class="search-box">
      <span class="search-icon">🔍</span>
      <input
        id="citySearch"
        type="text"
        :value="searchQuery"
        @input="onSearchInput"
        placeholder="도시 이름으로 검색 (예: 서울)"
      />
    </div>
    <transition name="fade">
      <p v-if="searchQuery" class="search-hint">
        <strong>{{ searchQuery }}</strong> 검색 결과 {{ filteredWeatherList.length }}건
      </p>
    </transition>

    <transition name="fade">
      <div v-if="statusMessage" class="status-bar">
        <span class="status-dot"></span>
        {{ statusMessage }}
      </div>
    </transition>

    <transition-group name="card" tag="div" class="card-list">
      <div
        v-for="city in filteredWeatherList"
        :key="city.id"
        class="weather-card"
        :class="{ active: selectedCityInfo?.name === city.name, hot: city.temp >= 25 }"
        @click="selectCity(city)"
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

        <button class="detail-btn" @click.stop="showDetail(city.name, city.status)">
          상세보기
        </button>
      </div>
    </transition-group>

    <p v-if="filteredWeatherList.length === 0" class="empty">검색 결과와 일치하는 도시가 없습니다.</p>
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.weather-mockup {
  max-width: 720px;
  margin: 0 auto;
  padding: 32px 24px;
  font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  color: #1f2933;
}

.header h2 {
  margin: 0 0 4px;
  font-size: 26px;
  font-weight: 700;
  letter-spacing: -0.5px;
}

.subtitle {
  margin: 0 0 24px;
  font-size: 14px;
  color: #7b8794;
}

.search-box {
  position: relative;
  margin-bottom: 8px;
}

.search-icon {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 14px;
  opacity: 0.5;
}

.search-box input {
  width: 100%;
  padding: 12px 14px 12px 38px;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  font-size: 14px;
  background: #f8fafc;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s, background 0.2s;
}

.search-box input:focus {
  border-color: #6366f1;
  background: #fff;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.12);
}

.search-hint {
  margin: 0 0 16px 4px;
  font-size: 13px;
  color: #6b7280;
}

.status-bar {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
  padding: 10px 14px;
  background: #eef2ff;
  border-radius: 10px;
  font-size: 13px;
  font-weight: 600;
  color: #4338ca;
}

.status-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #6366f1;
  flex-shrink: 0;
}

.card-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 16px;
}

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

.empty {
  margin-top: 24px;
  text-align: center;
  font-size: 13px;
  color: #9ca3af;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.card-move,
.card-enter-active,
.card-leave-active {
  transition: all 0.25s ease;
}
.card-enter-from,
.card-leave-to {
  opacity: 0;
  transform: scale(0.95);
}
.card-leave-active {
  position: absolute;
}
</style>
