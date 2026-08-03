<script setup>
import { ref, computed, watch, watchEffect } from 'vue'
import BaseDashboardCard from './BaseDashboardCard.vue'
import SearchBar from './SearchBar.vue'
import WeatherCard from './WeatherCard.vue'
import KoreaMap from './KoreaMap.vue'
import WeatherDetailModal from './WeatherDetailModal.vue'
import DialectQuiz from './DialectQuiz.vue'

const dialectList = ref([
  {
    id: 'gyeonggi',
    name: '경기도',
    emoji: '🏙️',
    color: '#3b5b92',
    summary: '표준어와 가장 가깝지만 모음이 살짝 바뀌고 말끝이 부드럽게 늘어져요.',
    items: [
      { word: '아부지', standard: '아버지', example: '학교 끝나고 아부지랑 놀아야지~' },
      { word: '봉다리', standard: '봉지', example: '이거 넣을 봉다리 없나?' },
      { word: '노놔먹자', standard: '나눠 먹자', example: '와 맛있겠다 이거 노놔먹자.' },
      { word: '먹구싶다', standard: '먹고 싶다', example: '와 진짜 먹구싶다.' },
    ],
  },
  {
    id: 'gangwon',
    name: '강원도',
    emoji: '⛰️',
    color: '#2f7a6f',
    summary: '느릿하고 정겨운 말투. 말끝에 "-드래요", "-니껴"가 자주 붙어요.',
    items: [
      {
        word: '감자바우',
        standard: '강원도 사람',
        example: '나도 감자바우래요.',
        note: '강원도 사람을 정겹게 이르는 말.',
      },
      {
        word: '참말로 그렇드래요',
        standard: '정말로 그렇다고 하더라고요',
        example: '아 글쎄, 참말로 그렇드래요.',
      },
      { word: '밥 먹었니껴?', standard: '밥 먹었어요?', example: '어서 와요, 밥 먹었니껴?' },
    ],
  },
  {
    id: 'chungcheong',
    name: '충청도',
    emoji: '🌾',
    color: '#c08a2e',
    summary: '느긋하게 늘여 말하는 게 특징. 음절이 뭉개지듯 줄어들어요.',
    items: [
      { word: '여 둔눠', standard: '여기 누워', example: '피곤하믄 여 둔눠.' },
      { word: '쩜매나', standard: '묶어놔', example: '거 좀 쩜매나!' },
      { word: '셔봐', standard: '세어봐', example: '뭐여~ 제대로 좀 셔봐~' },
    ],
  },
  {
    id: 'jeolla',
    name: '전라도',
    emoji: '🍚',
    color: '#4a7c3f',
    summary: '"~당께, ~랑께" 같은 어미와 만능 대명사 "거시기"가 대표적이에요.',
    items: [
      { word: '~당께 / ~랑께', standard: '~야 / ~니까', example: '나 지금 바쁘당께!' },
      {
        word: '거시기',
        standard: '저기, 그거',
        example: '거시기 좀 갖다 줘봐.',
        note: '이름이 얼른 떠오르지 않는 모든 것을 가리키는 만능 단어.',
      },
      { word: '~했능가? / ~당가?', standard: '~했어? / ~잖아', example: '너 그거 다 했능가?' },
    ],
  },
  {
    id: 'gyeongsang',
    name: '경상도',
    emoji: '🌊',
    color: '#b8362e',
    summary: '억양이 세고 말이 짧아요. 표준어인 줄 몰랐던 단어도 숨어 있어요.',
    items: [
      {
        word: '정구지',
        standard: '부추',
        example: '정구지 부침개 해 먹자.',
        note: '백합과의 다년생 초본 식물. 경상·전라·충청 방언으로 "정구지"라 합니다.',
      },
      {
        word: '단디',
        standard: '단단히 (야무지게 / 제대로)',
        example: '일 좀 단디 해라!',
        note: '"단단히"의 경상도 방언. (예: "문 단디 걸어 잠가라")',
      },
      {
        word: '고마',
        standard: '그만 (이제 그쳐라)',
        example: '마, 고마 해라.',
        note: '"고마"는 "고구마"의 방언이기도 하지만, 부사로 쓰이면 "그만"을 뜻합니다.',
      },
      {
        word: '식겁하다',
        standard: '식겁하다 — 사실은 표준어!',
        example: '어제 진짜 식겁했다!',
        note: '사투리로 오해받지만 표준국어대사전에 등재된 정식 표준어. 뜻밖에 놀라 비명이 나오거나 가슴이 철렁하다는 뜻.',
      },
      {
        word: '맥이 가다 / 매개 지다',
        standard: '손해를 보다 / 속임을 당하다',
        example: '너 오늘 장터 갔다가 완전 맥이 가 왔네?',
        note: '남에게 속거나 어떤 일로 손해를 입는다는 뜻의 경상도 방언.',
      },
    ],
  },
])

const searchQuery = ref('')
const selectedRegionInfo = ref(null)
const statusMessage = ref('')
const detailRegion = ref(null)

// 검색 필터 (computed): 지역명 / 사투리 단어 / 표준어 중 하나라도 일치하면 노출
const filteredDialectList = computed(() => {
  const keyword = searchQuery.value.trim()
  if (!keyword) return dialectList.value

  return dialectList.value.filter((region) => {
    if (region.name.includes(keyword)) return true
    return region.items.some(
      (item) => item.word.includes(keyword) || item.standard.includes(keyword),
    )
  })
})

const matchedIds = computed(() =>
  searchQuery.value.trim() ? filteredDialectList.value.map((region) => region.id) : [],
)

const onUpdateQuery = (value) => {
  searchQuery.value = value
}

const selectRegion = (region) => {
  selectedRegionInfo.value = region
}

const showDetail = (region) => {
  selectedRegionInfo.value = region
  detailRegion.value = region
}

const closeDetail = () => {
  detailRegion.value = null
}

// selectedRegionInfo 감시: 상태바 문구가 바뀔 때마다 콘솔로그 출력
watch(selectedRegionInfo, (newRegion) => {
  if (!newRegion) return
  statusMessage.value = `${newRegion.name} 사투리 ${newRegion.items.length}개를 보고 있어요.`
  console.log('[watch] 상태바 문구 변경:', statusMessage.value)
})

// searchQuery 감시: 타이핑할 때마다 변하는 검색어를 콘솔로그로 추적
watchEffect(() => {
  console.log('[watchEffect] 검색어:', searchQuery.value)
})
</script>

<template>
  <div class="dialect-app">
    <header class="header">
      <p class="eyebrow">八 道 方 言</p>
      <h2>팔도 사투리 사전</h2>
      <div class="header-rule">
        <span></span><i>❋</i><span></span>
      </div>
      <p class="subtitle">지도에서 도를 누르거나 카드를 눌러 지역별 사투리를 확인해보세요</p>
    </header>

    <BaseDashboardCard>
      <SearchBar :search-query="searchQuery" @update-query="onUpdateQuery" />
      <transition name="fade">
        <p v-if="searchQuery" class="search-hint">
          <strong>{{ searchQuery }}</strong> 검색 결과 {{ filteredDialectList.length }}개 지역
        </p>
      </transition>
    </BaseDashboardCard>

    <transition name="fade">
      <div
        v-if="statusMessage"
        class="status-bar"
        :style="{ '--region-color': selectedRegionInfo?.color }"
      >
        <span class="status-dot"></span>
        {{ statusMessage }}
      </div>
    </transition>

    <BaseDashboardCard title="지도에서 고르기">
      <p class="map-hint">누르면 해당 지역의 사투리가 바로 펼쳐져요</p>
      <KoreaMap
        :regions="dialectList"
        :selected-id="selectedRegionInfo?.id ?? ''"
        :matched-ids="matchedIds"
        @select-region="showDetail"
      />
    </BaseDashboardCard>

    <BaseDashboardCard title="지역별 사투리">
      <transition-group name="card" tag="div" class="card-list">
        <WeatherCard
          v-for="(region, index) in filteredDialectList"
          :key="region.id"
          :region="region"
          :active="selectedRegionInfo?.id === region.id"
          :style="{ transitionDelay: `${index * 40}ms` }"
          @select-card="selectRegion"
          @click-detail="showDetail"
        />
      </transition-group>

      <p v-if="filteredDialectList.length === 0" class="empty">
        검색어와 일치하는 사투리가 없습니다.
      </p>
    </BaseDashboardCard>

    <DialectQuiz />

    <WeatherDetailModal :region="detailRegion" @close="closeDetail" />
  </div>
</template>

<style scoped>
* {
  box-sizing: border-box;
}

.dialect-app {
  max-width: 760px;
  margin: 0 auto;
  padding: 40px 26px 56px;
  font-family: 'Griun PolSensibility', 'Nanum Myeongjo', serif;
  color: #2b2620;
  background: #faf6ea;
  background-image:
    radial-gradient(circle at 18% 12%, rgba(184, 54, 46, 0.045) 0, transparent 42%),
    radial-gradient(circle at 82% 78%, rgba(59, 91, 146, 0.045) 0, transparent 44%);
}

.header {
  text-align: center;
  margin-bottom: 30px;
}

.eyebrow {
  margin: 0 0 8px;
  font-size: 12px;
  letter-spacing: 0.5em;
  text-indent: 0.5em;
  color: #a2977c;
}

.header h2 {
  margin: 0;
  font-family: 'Griun PolSensibility', 'Nanum Myeongjo', serif;
  font-size: 32px;
  font-weight: 900;
  letter-spacing: 0.1em;
}

.header-rule {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  margin: 14px auto 12px;
  max-width: 260px;
}

.header-rule span {
  flex: 1;
  height: 1px;
  background: #cabfa2;
}

.header-rule i {
  font-style: normal;
  font-size: 11px;
  color: #b8362e;
}

.subtitle {
  margin: 0;
  font-size: 14px;
  color: #7a7059;
}

.search-hint {
  margin: 10px 0 0 2px;
  font-size: 13px;
  color: #7a7059;
}

.status-bar {
  display: flex;
  align-items: center;
  gap: 9px;
  margin-bottom: 22px;
  padding: 11px 15px;
  background: color-mix(in srgb, var(--region-color, #2b2620) 9%, #faf6ea);
  border-left: 3px solid var(--region-color, #2b2620);
  font-size: 13.5px;
  font-weight: 700;
  color: var(--region-color, #2b2620);
  transition: background 0.25s ease, color 0.25s ease, border-color 0.25s ease;
}

.status-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--region-color, #2b2620);
  flex-shrink: 0;
}

.map-hint {
  margin: 0 0 12px;
  text-align: center;
  font-size: 12.5px;
  color: #a2977c;
}

.card-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
  gap: 16px;
}

.empty {
  margin-top: 26px;
  text-align: center;
  font-size: 13.5px;
  color: #a2977c;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

.card-move {
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.card-enter-active {
  transition: opacity 0.35s ease, transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.card-leave-active {
  transition: opacity 0.18s ease, transform 0.18s ease;
  position: absolute;
}
.card-enter-from {
  opacity: 0;
  transform: translateY(16px) scale(0.85);
}
.card-leave-to {
  opacity: 0;
  transform: scale(0.85);
}
</style>
