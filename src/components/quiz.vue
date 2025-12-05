<script setup>
import { quizData } from "../data/quizData";
import { ref } from "vue";

const currentIndex = ref(0);
const isDisable = ref(true);
// const selectedOption = ref(null);
const selectedOption = ref({ value: null, isCorrect: null });
const isFinish = ref(false);
const score = ref(0);

function changeIndex() {
  if (currentIndex.value < quizData.length - 1) {
    currentIndex.value++;
    isDisable.value = true;
    selectedOption.value = { value: null, isCorrect: null };
  } else {
    isFinish.value = true;
  }
}
function selectOption(option) {
  const correct = quizData[currentIndex.value].correctAnswer === option;
  selectedOption.value = { value: option, isCorrect: correct };
  isDisable.value = false;
  if (correct) score.value++;
}
const playAgain = () => {
  isFinish.value = false;
  currentIndex.value = 0;
  score.value = 0;
  isDisable.value = true;
  selectedOption.value = { value: null, isCorrect: null };
};
</script>

<template>
  <div
    v-if="isFinish"
    class="bg-white text-slate-800 max-w-md mx-auto p-6 border border-black rounded-md text-center font-semibold"
  >
    <p>Your score is {{ score }} out of {{ quizData.length }}</p>
    <button
      class="block mx-auto px-4 py-1.5 rounded-md text-white mt-5 bg-blue-900"
      @click="playAgain"
    >
      Play Again
    </button>
  </div>

  <div
    v-else
    class="bg-white text-slate-800 max-w-md mx-auto p-6 border border-black rounded-md"
  >
    <h2 class="border-b-2 border-slate-400 pb-1.5 text-2xl font-semibold">
      Quiz App
    </h2>
    <div>
      <p class="font-semibold text-lg my-2 mt-5">
        {{ quizData[currentIndex].id }}. {{ quizData[currentIndex].question }}
      </p>
      <p>{{ score }} / {{ quizData.length }}</p>
      <div>
        <p
          :class="[
            'border border-slate-400 my-3 p-1.5 rounded-md cursor-pointer hover:bg-gray-200',
            selectedOption.value === quizOption && selectedOption.isCorrect
              ? 'bg-green-400'
              : '',
            selectedOption.value === quizOption && !selectedOption.isCorrect
              ? 'bg-red-400'
              : '',
            { 'opacity-50 pointer-events-none': !isDisable },
          ]"
          @click="selectOption(quizOption)"
          v-for="quizOption in quizData[currentIndex].options"
        >
          {{ quizOption }}
        </p>
      </div>
    </div>
    <div class="flex justify-end">
      <button
        :disabled="isDisable"
        class="px-4 py-1.5 rounded-md text-white mt-5 bg-blue-900"
        @click="changeIndex"
      >
        {{ currentIndex < quizData.length - 1 ? "Next" : "Finish" }}
      </button>
    </div>
  </div>
</template>
