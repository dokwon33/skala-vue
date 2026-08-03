<script setup>
import { ref, computed, watch, watchEffect } from 'vue'
import BaseDashboardCard from './BaseDashboardCard.vue'
import SearchBar from './SearchBar.vue'
import WeatherCard from './WeatherCard.vue'

const weatherList = ref([
  { id: 'city_01', name: '서울', temp: 28, status: '맑음' },
  { id: 'city_02', name: '수원', temp: 24, status: '비' },
  { id: 'city_03', name: '부산', temp: 26, status: '구름' },
])

const searchQuery = ref('')
const selectedCityInfo = ref(null)
const statusMessage = ref('')

// 검색 도시 (computed): searchQuery가 비어 있으면 원본 리스트, 아니면 이름이 포함된 항목만 필터링
const filteredWeatherList = computed(() => {
  if (!searchQuery.value.trim()) return weatherList.value
  return weatherList.value.filter((city) => city.name.includes(searchQuery.value.trim()))
})

const onUpdateQuery = (value) => {
  searchQuery.value = value
}

const selectCity = (city) => {
  selectedCityInfo.value = city
}

const showDetail = (city) => {
  window.alert(`${city.name}의 현재 날씨는 [${city.status}] 상태입니다.`)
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

    <BaseDashboardCard>
      <SearchBar :search-query="searchQuery" @update-query="onUpdateQuery" />
      <transition name="fade">
        <p v-if="searchQuery" class="search-hint">
          <strong>{{ searchQuery }}</strong> 검색 결과 {{ filteredWeatherList.length }}건
        </p>
      </transition>
    </BaseDashboardCard>

    <transition name="fade">
      <div v-if="statusMessage" class="status-bar">
        <span class="status-dot"></span>
        {{ statusMessage }}
      </div>
    </transition>

    <BaseDashboardCard title="날씨 현황">
      <transition-group name="card" tag="div" class="card-list">
        <WeatherCard
          v-for="city in filteredWeatherList"
          :key="city.id"
          :city="city"
          :active="selectedCityInfo?.name === city.name"
          @select-card="selectCity"
          @click-detail="showDetail"
        />
      </transition-group>

      <p v-if="filteredWeatherList.length === 0" class="empty">
        검색 결과와 일치하는 도시가 없습니다.
      </p>
    </BaseDashboardCard>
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

.search-hint {
  margin: 8px 0 0 4px;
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
