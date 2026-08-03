<script setup>
import WeatherParent from './components/WeatherParent.vue'
</script>

<template>
  <WeatherParent />
</template>

<style>
@font-face {
  font-family: 'Griun PolSensibility';
  src: url('./assets/Griun_PolSensibility-Rg.ttf') format('truetype');
  font-weight: normal;
  font-style: normal;
  font-display: swap;
}

body {
  margin: 0;
  background: #faf6ea;
  font-family: 'Griun PolSensibility', 'Nanum Myeongjo', serif;
}
</style>
