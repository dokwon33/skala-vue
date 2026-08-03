<script setup>
defineProps({
  searchQuery: {
    type: String,
    default: '',
  },
})

const emit = defineEmits(['update-query'])

const onInput = (e) => {
  emit('update-query', e.target.value)
}
</script>

<template>
  <div class="search-box">
    <span class="search-icon">🔍</span>
    <input
      id="dialectSearch"
      type="text"
      :value="searchQuery"
      @input="onInput"
      placeholder="지역·사투리·표준어로 검색 (예: 정구지, 경상)"
    />
  </div>
</template>

<style scoped>
.search-box {
  position: relative;
}

.search-icon {
  position: absolute;
  left: 15px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 13px;
  opacity: 0.45;
}

.search-box input {
  width: 100%;
  padding: 13px 15px 13px 40px;
  border: 1.5px solid #cabfa2;
  background: #faf7ee;
  font-family: 'Griun PolSensibility', 'Nanum Myeongjo', serif;
  font-size: 14.5px;
  color: #2b2620;
  outline: none;
  box-sizing: border-box;
  transition: border-color 0.2s ease, background 0.2s ease;
}

.search-box input::placeholder {
  color: #a2977c;
}

.search-box input:focus {
  border-color: #2b2620;
  background: #fffdf6;
}
</style>
