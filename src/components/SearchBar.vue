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
      id="citySearch"
      type="text"
      :value="searchQuery"
      @input="onInput"
      placeholder="도시 이름으로 검색 (예: 서울)"
    />
  </div>
</template>

<style scoped>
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
  box-sizing: border-box;
  transition: border-color 0.2s, box-shadow 0.2s, background 0.2s;
}

.search-box input:focus {
  border-color: #6366f1;
  background: #fff;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.12);
}
</style>
