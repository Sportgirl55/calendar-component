<script setup>
import CalendarComponent from './components/CalendarComponent.vue'
import { ref } from 'vue'

const selectedDate = ref('')

function handleSelect(date) {
  selectedDate.value = date
}
</script>

<template>
  <div class="app">
    <CalendarComponent @dateSelected="handleSelect" initialDate="" />
    <!-- отображается выбранная дата, чтоб показать работу emit. Хотя она тут избыточна -->
    <p v-if="selectedDate">Выбрана дата {{ new Date(selectedDate).toLocaleDateString() }}</p>
  </div>
</template>

<style scoped>
.app {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  width: 400px;
}
</style>
