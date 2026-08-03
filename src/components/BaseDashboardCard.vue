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
    <h3 v-if="title" class="dashboard-card__title">{{ title }}</h3>
    <div class="dashboard-card__body">
      <slot />
    </div>
  </section>
</template>

<style scoped>
.dashboard-card {
  margin-bottom: 20px;
}

.dashboard-card__title {
  margin: 0 0 10px 4px;
  font-size: 13px;
  font-weight: 700;
  color: #7b8794;
  text-transform: uppercase;
  letter-spacing: 0.4px;
}

.dashboard-card__body {
  width: 100%;
}
</style>
