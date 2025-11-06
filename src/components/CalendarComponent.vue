<script setup>
import { ref, defineProps, defineEmits, computed } from 'vue'
import { WEEKDAYS_RU, MONTH_NAMES_RU, WEEKDAYS_EN, MONTH_NAMES_EN } from '../constants.js'
import { firstDayOfMonth, monthDays, isToday } from '../utils/utilities.js'
import { v4 as uuid } from 'uuid'

const props = defineProps({
  initialDate: {
    type: String,
    default: null,
  },
})

const selectedLanguage = ref('RU')

function changeLanguage() {
  selectedLanguage.value = selectedLanguage.value === 'RU' ? 'EN' : 'RU'
}

const languageData = computed(() => ({
  monthNames: selectedLanguage.value === 'RU' ? MONTH_NAMES_RU : MONTH_NAMES_EN,
  weekdays: selectedLanguage.value === 'RU' ? WEEKDAYS_RU : WEEKDAYS_EN,
}))

const currentDate = ref(new Date())
const selectedDate = ref(props.initialDate || '')
const currentMonth = ref(
  selectedDate.value ? new Date(selectedDate.value).getMonth() : currentDate.value.getMonth(),
)
const currentYear = ref(
  selectedDate.value ? new Date(selectedDate.value).getFullYear() : currentDate.value.getFullYear(),
)

const emit = defineEmits(['dateSelected'])

function dateSelected(event) {
  const newDate = event.target.value
  selectedDate.value = newDate

  if (!newDate) return

  const parsedDate = new Date(newDate)
  if (!isNaN(parsedDate.getTime())) {
    currentYear.value = parsedDate.getFullYear()
    currentMonth.value = parsedDate.getMonth()
  }

  emit('dateSelected', newDate)
}

function createDate(day, month, year, empty = false) {
  const fullDate = empty
    ? ''
    : `${year}-${String(month + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`

  return {
    day: empty ? '' : day,
    fullDate,
    isToday: !empty && isToday(new Date(fullDate)),
    empty,
    id: uuid(),
  }
}

function generateGrid(year, month) {
  const firstDay = firstDayOfMonth(year, month)
  const totalDays = monthDays(year, month)
  const days = []

  for (let i = 1; i < firstDay; i++) {
    days.push(createDate(null, null, null, true))
  }
  for (let i = 1; i <= totalDays; i++) {
    days.push(createDate(i, month, year))
  }

  return days
}

const calendarDays = computed(() => generateGrid(currentYear.value, currentMonth.value))

function prevMonth() {
  if (currentMonth.value === 0) {
    currentMonth.value = 11
    currentYear.value -= 1
  } else {
    currentMonth.value -= 1
  }
}
function nextMonth() {
  if (currentMonth.value === 11) {
    currentMonth.value = 0
    currentYear.value += 1
  } else {
    currentMonth.value += 1
  }
}

function handleDayClick(date) {
  selectedDate.value = date
  emit('dateSelected', date)
}
</script>
<template>
  <div class="calendar__container">
    <div class="calendar__header">
      <h1>Календарь</h1>
      <div class="calendar__arrows">
        <button class="calendar__arrows_left" @click="prevMonth">&#9650;</button>
        <span>{{ languageData.monthNames[currentMonth] }} {{ currentYear }} </span>
        <button class="calendar__arrows_right" @click="nextMonth">&#9660;</button>
      </div>
    </div>
    <div class="calendar__grid">
      <div class="calendar__weekdays">
        <div v-for="weekday in languageData.weekdays" class="calendar__weekday" :key="weekday">
          {{ weekday }}
        </div>
      </div>
      <div class="calendar__days">
        <div
          v-for="day in calendarDays"
          class="calendar__day"
          :key="day.id"
          @click="!day.empty && handleDayClick(day.fullDate)"
          :class="{
            active: !day.empty && day.fullDate === selectedDate,
            today: !day.empty && isToday(new Date(day.fullDate)),
            empty: day.empty,
          }"
        >
          {{ day.day }}
        </div>
      </div>
    </div>
  </div>
  <div class="calendar__input">
    <input
      type="date"
      name="input-date"
      id="input-date"
      class="input"
      @change="dateSelected"
      v-model="selectedDate"
    />
    <button class="calendar__button" @click="changeLanguage" type="button">
      Язык: {{ selectedLanguage }}
    </button>
  </div>
</template>

<style scoped>
.calendar__header {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.calendar__weekdays {
  display: flex;
  align-items: center;
  height: 40px;
  gap: 12px;
}

.calendar__weekday,
.calendar__day {
  width: 28px;
  height: 28px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.calendar__days {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  align-items: center;
}

.calendar__day {
  cursor: pointer;
}

.calendar__day:hover {
  background-color: lightgray;
  border-radius: 50%;
}

.calendar__arrows {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 20px;
  width: 100%;
}

.calendar__arrows_left,
.calendar__arrows_right {
  font-size: 16px;
  transform: rotate(-90deg);
  background: none;
  border: none;
  outline: none;
  cursor: pointer;
}

.calendar__arrows_right:hover,
.calendar__arrows_left:hover {
  color: gray;
}

.calendar__input {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  margin-top: 65px;
}

.input {
  height: 26px;
}

.calendar__button {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 30px;
  border: none;
  border-radius: 5px;
  background-color: #1976d2;
  color: white;
  cursor: pointer;
}

.active {
  background-color: #1976d2;
  color: white;
  border-radius: 50%;
}

.today {
  outline: 2px solid #0628eb;
  border-radius: 50%;
}

.calendar__day.empty {
  cursor: default;
  background: none;
}

.calendar__day.empty:hover {
  background: none;
}
</style>
