<script setup>
import {ref, onMounted, onUpdated, onUnmounted} from 'vue'

const count = ref(0)
let timerId = null

// 생성(Creation) 단계 = <script setup> 본문 그 자체
console.log('1. [setup] 컴포넌트가 메모리에 생성되었습니다. (DOM 접근 불가)')

onMounted(() => {
    console.log('2. [onMounted] 컴포넌트가 화면에 마운트되었습니다. (DOM 접근 가능)')
    timerId = setInterval(() => {
        count.value++
    }, 3000)
})
onUpdated(() => {
    console.log('3. [onUpdated] 데이터가 변경되어 화면을 새롭게 그렸습니다. (현재 count: ${count.value})')
})

onUnmounted(() => {
    clearInterval(timerId)
    console.log('4. [onUnmounted] 컴포넌트가 화면에서 제거되었습니다. 타이머 청소 완료! ')
})
</script>