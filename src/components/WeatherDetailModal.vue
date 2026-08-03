<script setup>
defineProps({
  region: {
    type: Object,
    default: null,
  },
})

defineEmits(['close'])
</script>

<template>
  <Teleport to="body">
    <transition name="backdrop-fade">
      <div v-if="region" class="modal-backdrop" @click.self="$emit('close')">
        <transition name="modal-pop" appear>
          <div v-if="region" class="modal-card" :style="{ '--region-color': region.color }">
            <button class="modal-close" @click="$emit('close')" aria-label="닫기">✕</button>

            <div class="modal-head">
              <span class="modal-icon">{{ region.emoji }}</span>
              <div>
                <h3 class="modal-title">{{ region.name }} 사투리</h3>
                <p class="modal-summary">{{ region.summary }}</p>
              </div>
            </div>

            <ul class="entry-list">
              <li v-for="item in region.items" :key="item.word" class="entry">
                <div class="entry-head">
                  <span class="entry-word">{{ item.word }}</span>
                  <span class="entry-arrow">→</span>
                  <span class="entry-standard">{{ item.standard }}</span>
                </div>
                <p class="entry-example">“{{ item.example }}”</p>
                <p v-if="item.note" class="entry-note">{{ item.note }}</p>
              </li>
            </ul>

            <button class="modal-confirm" @click="$emit('close')">닫기</button>
          </div>
        </transition>
      </div>
    </transition>
  </Teleport>
</template>

<style scoped>
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(43, 38, 32, 0.5);
  backdrop-filter: blur(3px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  z-index: 999;
}

.modal-card {
  position: relative;
  width: min(430px, 92vw);
  max-height: 82vh;
  overflow-y: auto;
  padding: 28px 26px 22px;
  background: #f4efe1;
  border: 2px solid #2b2620;
  box-shadow: 5px 5px 0 rgba(43, 38, 32, 0.35);
  font-family: 'Griun PolSensibility', 'Nanum Myeongjo', serif;
  color: #2b2620;
}

.modal-close {
  position: absolute;
  top: 12px;
  right: 12px;
  width: 27px;
  height: 27px;
  border: 1px solid #cabfa2;
  background: transparent;
  color: #7a7059;
  font-size: 12px;
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease;
}

.modal-close:hover {
  background: #2b2620;
  color: #f4efe1;
}

.modal-head {
  display: flex;
  gap: 13px;
  align-items: flex-start;
  margin-bottom: 20px;
  padding: 0 30px 16px 0;
  border-bottom: 2px solid #2b2620;
}

.modal-icon {
  font-size: 32px;
  line-height: 1;
  animation: icon-bounce 1.8s ease-in-out infinite;
}

.modal-title {
  margin: 0 0 5px;
  font-size: 20px;
  font-weight: 700;
  letter-spacing: 0.08em;
  color: var(--region-color);
}

.modal-summary {
  margin: 0;
  font-size: 12.5px;
  line-height: 1.65;
  color: #6b6350;
}

.entry-list {
  list-style: none;
  margin: 0 0 22px;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 13px;
}

.entry {
  padding: 13px 15px;
  background: #fffdf6;
  border: 1px solid #ded4b9;
  border-left: 3px solid var(--region-color);
}

.entry-head {
  display: flex;
  align-items: baseline;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 7px;
}

.entry-word {
  font-size: 15px;
  font-weight: 700;
}

.entry-arrow {
  color: #c0b596;
  font-size: 12px;
}

.entry-standard {
  font-size: 13px;
  font-weight: 700;
  color: var(--region-color);
}

.entry-example {
  margin: 0;
  font-size: 13px;
  line-height: 1.6;
  color: #4e4736;
}

.entry-note {
  margin: 7px 0 0;
  padding-top: 7px;
  border-top: 1px dashed #ded4b9;
  font-size: 11.5px;
  line-height: 1.6;
  color: #8a8069;
}

.modal-confirm {
  width: 100%;
  padding: 11px 0;
  border: 1.5px solid #2b2620;
  background: #2b2620;
  color: #f4efe1;
  font-family: inherit;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.1em;
  cursor: pointer;
  transition: background 0.18s ease, border-color 0.18s ease, transform 0.15s ease;
}

.modal-confirm:hover {
  background: var(--region-color);
  border-color: var(--region-color);
}

.modal-confirm:active {
  transform: translateY(1px);
}

@keyframes icon-bounce {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-6px);
  }
}

.backdrop-fade-enter-active,
.backdrop-fade-leave-active {
  transition: opacity 0.2s ease;
}
.backdrop-fade-enter-from,
.backdrop-fade-leave-to {
  opacity: 0;
}

.modal-pop-enter-active {
  transition: opacity 0.25s ease, transform 0.35s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.modal-pop-leave-active {
  transition: opacity 0.15s ease, transform 0.15s ease;
}
.modal-pop-enter-from {
  opacity: 0;
  transform: scale(0.85) translateY(12px);
}
.modal-pop-leave-to {
  opacity: 0;
  transform: scale(0.92);
}
</style>
