<script setup>
defineProps({
  title: {
    type: String,
    default: '',
  },
})
</script>

<template>
  <section class="dashboard-card">
    <h3 v-if="title" class="dashboard-card__title">
      <span class="brush"></span>{{ title }}
    </h3>
    <div class="dashboard-card__body">
      <slot />
    </div>
  </section>
</template>

<style scoped>
.dashboard-card {
  margin-bottom: 26px;
}

.dashboard-card__title {
  display: flex;
  align-items: center;
  gap: 9px;
  margin: 0 0 14px;
  font-family: 'Griun PolSensibility', 'Nanum Myeongjo', serif;
  font-size: 15px;
  font-weight: 700;
  color: #2b2620;
  letter-spacing: 0.12em;
}

.brush {
  width: 14px;
  height: 2px;
  background: #b8362e;
  flex-shrink: 0;
}

.dashboard-card__body {
  width: 100%;
}
</style>
