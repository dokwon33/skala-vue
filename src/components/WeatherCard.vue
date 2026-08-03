<script setup>
const props = defineProps({
  region: {
    type: Object,
    required: true,
  },
  active: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['select-card', 'click-detail'])

const onSelect = () => {
  emit('select-card', props.region)
}

const onDetail = () => {
  emit('click-detail', props.region)
}
</script>

<template>
  <div
    class="dialect-card"
    :class="{ active: active }"
    :style="{ '--region-color': region.color }"
    @click="onSelect"
  >
    <div class="card-top">
      <h3>{{ region.name }}</h3>
      <span class="icon">{{ region.emoji }}</span>
    </div>

    <p class="summary">{{ region.summary }}</p>

    <ul class="preview">
      <li v-for="item in region.items.slice(0, 2)" :key="item.word">
        <span class="dialect-word">{{ item.word }}</span>
        <span class="arrow">→</span>
        <span class="standard-word">{{ item.standard }}</span>
      </li>
    </ul>

    <span class="badge">표현 {{ region.items.length }}개</span>

    <button class="detail-btn" @click.stop="onDetail">전체 보기</button>
  </div>
</template>

<style scoped>
.dialect-card {
  position: relative;
  display: flex;
  flex-direction: column;
  padding: 20px 19px 19px;
  background: #fffdf6;
  border: 1.5px solid #cabfa2;
  cursor: pointer;
  font-family: 'Griun PolSensibility', 'Nanum Myeongjo', serif;
  transition: transform 0.22s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.22s ease,
    border-color 0.22s ease;
}

/* 좌상단 단청빛 모서리 장식 */
.dialect-card::before {
  content: '';
  position: absolute;
  top: -1.5px;
  left: -1.5px;
  width: 26px;
  height: 26px;
  border-top: 3px solid var(--region-color);
  border-left: 3px solid var(--region-color);
  opacity: 0.75;
  transition: width 0.22s ease, height 0.22s ease;
}

.dialect-card:hover {
  transform: translateY(-5px);
  box-shadow: 5px 6px 0 #e4dcc4;
  border-color: #b3a583;
}

.dialect-card:hover::before {
  width: 34px;
  height: 34px;
}

.dialect-card:active {
  transform: translateY(-1px);
}

.dialect-card.active {
  border-color: var(--region-color);
  box-shadow: 5px 6px 0 color-mix(in srgb, var(--region-color) 22%, transparent);
}

.card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 11px;
}

.card-top h3 {
  margin: 0;
  font-size: 18px;
  font-weight: 700;
  letter-spacing: 0.06em;
  color: var(--region-color);
}

.icon {
  font-size: 21px;
}

.summary {
  margin: 0 0 15px;
  font-size: 12.5px;
  line-height: 1.7;
  color: #6b6350;
}

.preview {
  list-style: none;
  margin: 0 0 15px;
  padding: 12px 0 0;
  border-top: 1px dashed #d9cfb4;
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.preview li {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 13px;
  flex-wrap: wrap;
}

.dialect-word {
  font-weight: 700;
  color: #2b2620;
}

.arrow {
  color: #c0b596;
  font-size: 11px;
}

.standard-word {
  color: #6b6350;
}

.badge {
  align-self: flex-start;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.08em;
  padding: 4px 10px;
  margin-bottom: 15px;
  border: 1px solid color-mix(in srgb, var(--region-color) 45%, transparent);
  color: var(--region-color);
}

.detail-btn {
  margin-top: auto;
  display: block;
  width: 100%;
  padding: 10px 0;
  border: 1.5px solid #2b2620;
  background: transparent;
  color: #2b2620;
  font-family: inherit;
  font-size: 13.5px;
  font-weight: 700;
  letter-spacing: 0.08em;
  cursor: pointer;
  transition: background 0.18s ease, color 0.18s ease, border-color 0.18s ease;
}

.detail-btn:hover {
  background: var(--region-color);
  border-color: var(--region-color);
  color: #fffdf6;
}
</style>
