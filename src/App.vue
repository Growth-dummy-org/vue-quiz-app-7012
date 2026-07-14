<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-quiz-key-123' // build variant 1
const html = ref('<b>Quiz</b>')
const rating = ref('')
</script>

<template>
  <main>
    <h1>Quiz</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="rating" placeholder="rating" />
  </main>
</template>
