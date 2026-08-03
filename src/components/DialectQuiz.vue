<script setup>
import { ref, computed } from 'vue'

const questions = [
  {
    region: '경상도',
    text: '다음 대화에서 빈칸에 들어갈 말로 가장 적절한 것은?',
    passage: ['롯데 팬: 니 롯데가?', '삼성 팬: _____. 삼서이다.'],
    options: ['어', '어어', '어어어', '어어어어', '어어어어어'],
    answer: 2,
    note: '경상도에서 "어"는 반복 횟수와 억양에 따라 뜻이 갈립니다. 짧게 끊는 "어"는 긍정(응)이지만, 세 번 이어 붙인 "어어어"는 부정(아니)이 됩니다.',
  },
  {
    region: '전라도',
    text: '"거시기 좀 갖다 줘봐"에서 \'거시기\'가 가리키는 것은?',
    options: [
      '반드시 특정한 물건 하나',
      '이름이 얼른 떠오르지 않는 모든 것',
      '사람을 부를 때만 쓰는 말',
      '음식을 가리키는 말',
    ],
    answer: 1,
    note: '"거시기"는 대상을 가리지 않는 만능 대명사입니다. 맥락만 맞으면 물건·사람·상황 무엇에나 쓸 수 있습니다.',
  },
  {
    region: '충청도',
    text: '"거 좀 쩜매나!"를 표준어로 옮기면?',
    options: ['그거 좀 묶어놔!', '그거 좀 치워놔!', '그거 좀 잡아놔!', '그거 좀 세워놔!'],
    answer: 0,
    note: '충청도 말은 음절이 뭉개지듯 줄어드는 것이 특징입니다. "쩜매다"는 "묶다"에 해당합니다.',
  },
  {
    region: '강원도',
    text: '강원도 어르신이 "밥 먹었니껴?"라고 물으셨습니다. 무슨 뜻일까요?',
    options: ['밥 먹었어요?', '밥 먹을래요?', '밥 남았어요?', '밥 맛있어요?'],
    answer: 0,
    note: '"-니껴"는 강원도에서 쓰이는 의문형 종결어미로, 표준어의 "-어요?"에 해당합니다.',
  },
  {
    region: '경기도',
    text: '"이거 넣을 봉다리 없나?"에서 \'봉다리\'의 표준어는?',
    options: ['봉지', '바구니', '상자', '자루'],
    answer: 0,
    note: '경기도 말은 표준어와 가장 가깝지만 이처럼 모음이 살짝 바뀌거나 말끝이 늘어지는 특징이 있습니다.',
  },
  {
    region: '경상도',
    text: '"정구지 부침개 해 먹자"라고 할 때, \'정구지\'의 표준어는?',
    options: ['부추', '미나리', '깻잎', '쑥갓'],
    answer: 0,
    note: '백합과의 다년생 초본 식물인 부추를 경상·전라·충청 지역에서 "정구지"라 부릅니다.',
  },
  {
    region: '전라도',
    text: '다음 문장을 표준어로 바르게 옮긴 것은?',
    passage: ['"나 지금 바쁘당께!"'],
    options: ['나 지금 바쁘다니까!', '나 지금 바빴어!', '나 지금 바쁠까?', '나 지금 안 바빠!'],
    answer: 0,
    note: '"~당께 / ~랑께"는 자기 말을 강조하거나 되풀이할 때 붙는 어미로, 표준어의 "~다니까"에 해당합니다.',
  },
  {
    region: '충청도',
    text: '"피곤하믄 여 둔눠."에서 \'여 둔눠\'의 뜻은?',
    options: ['여기 누워', '여기 둬', '여기 들어와', '여기 돌아와'],
    answer: 0,
    note: '"여"는 "여기", "둔눠"는 "누워"가 줄어든 말입니다. 충청도 특유의 느긋한 축약이 잘 드러납니다.',
  },
  {
    region: '강원도',
    text: '강원도 사람을 정겹게 이르는 말은?',
    options: ['감자바우', '산바라지', '옥수수동이', '메밀네'],
    answer: 0,
    note: '감자 농사가 많은 고장이라는 데서 온 별칭으로, 강원도 사람들이 스스로를 부를 때도 씁니다.',
  },
  {
    region: '경기도',
    text: '"와 맛있겠다 이거 노놔먹자."에서 \'노놔먹자\'의 표준어는?',
    options: ['나눠 먹자', '남겨 먹자', '놓고 먹자', '녹여 먹자'],
    answer: 0,
    note: '"나누다"가 "노느다"로 바뀐 형태입니다. 경기 지역에서 흔히 쓰이는 말입니다.',
  },
  {
    region: '경상도',
    text: '"어제 진짜 식겁했다!"에서 \'식겁하다\'는 표준국어대사전에 등재되어 있을까요?',
    options: ['방언이므로 등재되어 있지 않다', '표준어로 등재되어 있다'],
    answer: 1,
    note: '경상도에서 워낙 자주 써서 사투리로 오해받지만, "뜻밖에 놀라 비명이 나오거나 가슴이 철렁하다"는 뜻의 정식 표준어입니다.',
  },
  {
    region: '전라도',
    text: '"너 그거 다 했능가?"에서 \'~했능가?\'에 해당하는 표준어는?',
    options: ['~했어?', '~할까?', '~했더라', '~하자'],
    answer: 0,
    note: '"~했능가? / ~당가?"는 전라도의 대표적인 의문형 어미로, 부드럽게 묻는 느낌을 줍니다.',
  },
  {
    region: '충청도',
    text: '"뭐여~ 제대로 좀 셔봐~"에서 \'셔봐\'의 뜻은?',
    options: ['세어봐', '서봐', '켜봐', '쉬어봐'],
    answer: 0,
    note: '"세어보다"가 "셔보다"로 줄어든 형태입니다. 말끝을 길게 늘이는 충청도 억양과 함께 자주 쓰입니다.',
  },
  {
    region: '강원도',
    text: '"아 글쎄, 참말로 그렇드래요."를 표준어로 옮기면?',
    options: [
      '정말로 그렇다고 하더라고요',
      '정말로 그럴 뻔했어요',
      '정말로 그러면 안 돼요',
      '정말로 그럴 줄 알았어요',
    ],
    answer: 0,
    note: '"-드래요"는 남에게 들은 말을 전할 때 쓰는 강원도 어미로, 표준어의 "-다고 하더라고요"에 해당합니다.',
  },
  {
    region: '경기도',
    text: '"와 진짜 먹구싶다."에서 드러나는 경기도 말의 특징은?',
    options: [
      '모음 ㅗ가 ㅜ로 바뀐다',
      '받침이 모두 사라진다',
      '문장 끝을 올려 발음한다',
      '어순이 뒤바뀐다',
    ],
    answer: 0,
    note: '"먹고 싶다"가 "먹구싶다"가 되듯, 경기 지역에서는 어미의 ㅗ가 ㅜ로 바뀌어 발음되는 일이 잦습니다.',
  },
]

const marks = ['①', '②', '③', '④', '⑤']

const studentName = ref('')
const examNo = '202112300015'

const current = ref(0)
const selected = ref(null)
const revealed = ref(false)
const record = ref([])
const finished = ref(false)

const question = computed(() => questions[current.value])
const total = questions.length
const score = computed(() => record.value.filter(Boolean).length)

const isCorrect = computed(() => selected.value === question.value.answer)

const grade = computed(() => {
  const ratio = score.value / total
  if (ratio === 1) return { name: '특급', desc: '뼛속까지 토박이십니다' }
  if (ratio >= 0.8) return { name: '1급', desc: '고향 어르신과 무리 없이 대화 가능' }
  if (ratio >= 0.6) return { name: '2급', desc: '알아는 듣지만 구사는 어색합니다' }
  if (ratio >= 0.4) return { name: '3급', desc: '드라마로 배운 티가 납니다' }
  if (ratio >= 0.2) return { name: '4급', desc: '분위기로 눈치껏 알아듣는 수준' }
  return { name: '5급', desc: '표준어의 길만을 걸어오셨군요' }
})

const choose = (index) => {
  if (revealed.value) return
  selected.value = index
}

const submit = () => {
  if (selected.value === null) return
  revealed.value = true
  record.value[current.value] = isCorrect.value
}

const next = () => {
  if (current.value + 1 >= total) {
    finished.value = true
    return
  }
  current.value += 1
  selected.value = null
  revealed.value = false
}

const restart = () => {
  current.value = 0
  selected.value = null
  revealed.value = false
  record.value = []
  finished.value = false
}
</script>

<template>
  <section class="exam">
    <div class="exam-sheet">
      <h2 class="exam-title">사투리 능력 고사</h2>

      <div class="exam-meta">
        <label class="meta-field">
          <span class="meta-label">성명</span>
          <input v-model="studentName" type="text" placeholder="뚫어뻥" maxlength="10" />
        </label>
        <div class="meta-field">
          <span class="meta-label">수험번호</span>
          <span class="meta-value">{{ examNo }}</span>
        </div>
      </div>

      <div class="rule"></div>

      <!-- 시험 진행 -->
      <div v-if="!finished" class="exam-body">
        <div class="progress-row">
          <span class="progress-text">{{ current + 1 }} / {{ total }} 문항</span>
          <span class="region-tag">{{ question.region }}</span>
        </div>

        <p class="question">
          <span class="q-no">{{ current + 1 }}.</span>
          <span>{{ question.text }}</span>
        </p>

        <div v-if="question.passage" class="passage">
          <p v-for="line in question.passage" :key="line">{{ line }}</p>
        </div>

        <ul class="options">
          <li v-for="(option, index) in question.options" :key="option">
            <button
              type="button"
              class="option"
              :class="{
                picked: selected === index,
                correct: revealed && index === question.answer,
                wrong: revealed && selected === index && index !== question.answer,
              }"
              @click="choose(index)"
            >
              <span class="mark">{{ marks[index] }}</span>
              <span class="option-text">{{ option }}</span>
            </button>
          </li>
        </ul>

        <transition name="reveal">
          <div v-if="revealed" class="explain">
            <p class="verdict" :class="isCorrect ? 'ok' : 'no'">
              {{ isCorrect ? '정답입니다' : '오답입니다' }}
              <span class="verdict-answer">
                정답 {{ marks[question.answer] }} {{ question.options[question.answer] }}
              </span>
            </p>
            <p class="note">{{ question.note }}</p>
          </div>
        </transition>

        <div class="actions">
          <button v-if="!revealed" class="btn primary" :disabled="selected === null" @click="submit">
            정답 확인
          </button>
          <button v-else class="btn primary" @click="next">
            {{ current + 1 >= total ? '성적 확인' : '다음 문항' }}
          </button>
        </div>
      </div>

      <!-- 성적표 -->
      <div v-else class="result">
        <p class="result-label">성적표</p>
        <p class="result-score">
          {{ score }}<span class="result-total"> / {{ total }}</span>
        </p>

        <div class="seal">
          <span class="seal-text">{{ grade.name }}</span>
        </div>

        <p class="result-desc">{{ grade.desc }}</p>
        <p class="result-name">
          <strong>{{ studentName || '뚫어뻥' }}</strong> 님, 위와 같이 판정합니다.
        </p>

        <button class="btn primary" @click="restart">다시 응시하기</button>
      </div>
    </div>
  </section>
</template>

<style scoped>
.exam {
  margin: 0 0 26px;
}

.exam-sheet {
  position: relative;
  padding: 30px 26px 26px;
  background: #f4efe1;
  border: 2px solid #2b2620;
  box-shadow: 4px 4px 0 #d8cfb6;
  font-family: 'Griun PolSensibility', 'Nanum Myeongjo', serif;
  color: #2b2620;
}

.exam-title {
  margin: 0 0 18px;
  text-align: center;
  font-family: 'Griun PolSensibility', 'Nanum Myeongjo', serif;
  font-size: 28px;
  font-weight: 900;
  letter-spacing: 0.14em;
}

.exam-meta {
  display: flex;
  justify-content: center;
  gap: 26px;
  flex-wrap: wrap;
  font-size: 14px;
}

.meta-field {
  display: flex;
  align-items: baseline;
  gap: 7px;
}

.meta-label {
  font-weight: 700;
}

.meta-field input {
  width: 88px;
  padding: 1px 2px;
  border: none;
  border-bottom: 1px solid #2b2620;
  background: transparent;
  font-family: inherit;
  font-size: 14px;
  color: inherit;
  outline: none;
}

.meta-field input::placeholder {
  color: #a89f88;
}

.rule {
  height: 3px;
  margin: 14px 0 22px;
  background: #2b2620;
}

.progress-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 14px;
  font-size: 12.5px;
}

.progress-text {
  color: #7a7059;
  letter-spacing: 0.04em;
}

.region-tag {
  padding: 3px 10px;
  border: 1px solid #2b2620;
  font-weight: 700;
  font-size: 12px;
}

.question {
  display: flex;
  gap: 8px;
  margin: 0 0 16px;
  font-size: 16.5px;
  line-height: 1.65;
}

.q-no {
  flex-shrink: 0;
  font-weight: 700;
}

.passage {
  margin: 0 0 20px;
  padding: 18px 20px;
  border: 1.5px solid #2b2620;
  background: #faf7ee;
}

.passage p {
  margin: 0 0 6px;
  font-size: 15px;
  line-height: 1.7;
}

.passage p:last-child {
  margin-bottom: 0;
}

.options {
  list-style: none;
  margin: 0 0 18px;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.option {
  display: flex;
  align-items: baseline;
  gap: 10px;
  width: 100%;
  padding: 9px 12px;
  border: 1px solid transparent;
  background: transparent;
  font-family: inherit;
  font-size: 15.5px;
  color: inherit;
  text-align: left;
  cursor: pointer;
  transition: background 0.15s ease, border-color 0.15s ease;
}

.option:hover {
  background: #eae3d1;
}

.option.picked {
  border-color: #2b2620;
  background: #eae3d1;
}

.option.correct {
  border-color: #2f6b46;
  background: #e6efe4;
  font-weight: 700;
}

.option.wrong {
  border-color: #b8362e;
  background: #f7e6e3;
  text-decoration: line-through;
  text-decoration-thickness: 1px;
}

.mark {
  flex-shrink: 0;
}

.explain {
  margin-bottom: 18px;
  padding: 15px 16px;
  border-left: 3px solid #2b2620;
  background: #ece5d3;
}

.verdict {
  display: flex;
  align-items: baseline;
  gap: 10px;
  flex-wrap: wrap;
  margin: 0 0 8px;
  font-size: 15px;
  font-weight: 700;
}

.verdict.ok {
  color: #2f6b46;
}

.verdict.no {
  color: #b8362e;
}

.verdict-answer {
  font-size: 13px;
  font-weight: 400;
  color: #6b6350;
}

.note {
  margin: 0;
  font-size: 13.5px;
  line-height: 1.75;
  color: #4e4736;
}

.actions {
  display: flex;
  justify-content: flex-end;
}

.btn {
  padding: 10px 22px;
  border: 1.5px solid #2b2620;
  background: #2b2620;
  color: #f4efe1;
  font-family: inherit;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: 0.06em;
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease, transform 0.12s ease;
}

.btn:hover:not(:disabled) {
  background: #b8362e;
  border-color: #b8362e;
}

.btn:active:not(:disabled) {
  transform: translateY(1px);
}

.btn:disabled {
  background: transparent;
  color: #a89f88;
  border-color: #cec5ac;
  cursor: not-allowed;
}

.result {
  text-align: center;
  padding: 10px 0 6px;
}

.result-label {
  margin: 0 0 12px;
  font-size: 13px;
  letter-spacing: 0.3em;
  color: #7a7059;
}

.result-score {
  margin: 0 0 20px;
  font-size: 46px;
  font-weight: 700;
  line-height: 1;
}

.result-total {
  font-size: 20px;
  color: #a89f88;
}

.seal {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 82px;
  height: 82px;
  margin-bottom: 16px;
  border: 3px solid #b8362e;
  border-radius: 4px;
  transform: rotate(-7deg);
  animation: stamp 0.45s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.seal-text {
  font-size: 26px;
  font-weight: 700;
  color: #b8362e;
  letter-spacing: 0.05em;
}

.result-desc {
  margin: 0 0 6px;
  font-size: 15px;
  font-weight: 700;
}

.result-name {
  margin: 0 0 22px;
  font-size: 13.5px;
  color: #6b6350;
}

@keyframes stamp {
  0% {
    opacity: 0;
    transform: rotate(-7deg) scale(2.2);
  }
  100% {
    opacity: 1;
    transform: rotate(-7deg) scale(1);
  }
}

.reveal-enter-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}
.reveal-enter-from {
  opacity: 0;
  transform: translateY(-6px);
}
</style>
