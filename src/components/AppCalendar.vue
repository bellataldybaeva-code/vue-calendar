<template>
  <div class="calendar">
    <div class="calendar-header">
      <button @click="prevMonth">1</button>
      <h2>{{ currentMonthName }} {{ currentYear }}</h2>
      <button @click="nextMonth">2</button>
    </div>

    <div class="weekdays">
      <div v-for="day in weekdays" :key="day" class="weekday">{{ day }}</div>
    </div>

    <div class="days">
      <div v-for="n in firstDayOfMonth" :key="`empty-${n}`" class="day empty"></div>
      <div
        v-for="day in daysInMonth"
        :key="day"
        :class="[
          'day',
          { 'today': isToday(currentYear, currentMonth, day) },
          { 'selected': isSelected(currentYear, currentMonth, day) }
        ]"
        @click="selectDate(day)"
      >
        {{ day }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AppCalendar',
  props: {
    initialDate: {
      type: String,
      default: null
    }
  },
  emits: ['date-selected'],
  data() {
    return {
      currentYear: null,
      currentMonth: null,
      selectedDate: null,
      months: [
        'Январь', 'Февраль', 'Март', 'Апрель', 'Май', 'Июнь',
        'Июль', 'Август', 'Сентябрь', 'Октябрь', 'Ноябрь', 'Декабрь'
      ],
      weekdays: ['Вс', 'Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб']
    };
  },
  computed: {
    currentMonthName() {
      return this.months[this.currentMonth];
    },
    daysInMonth() {
      return new Date(this.currentYear, this.currentMonth + 1, 0).getDate();
    },
    firstDayOfMonth() {
      return new Date(this.currentYear, this.currentMonth, 1).getDay();
    }
  },
  mounted() {
    const today = new Date();
    let initDate = today;

    if (this.initialDate) {
      const [y, m, d] = this.initialDate.split('-').map(Number);
      const date = new Date(y, m - 1, d);
      if (!isNaN(date.getTime())) {
        initDate = date;
        this.selectedDate = new Date(date);
      }
    }

    this.currentYear = initDate.getFullYear();
    this.currentMonth = initDate.getMonth();
    if (!this.selectedDate) {
      this.selectedDate = new Date(initDate);
    }
  },
  methods: {
    prevMonth() {
      if (this.currentMonth === 0) {
        this.currentYear--;
        this.currentMonth = 11;
      } else {
        this.currentMonth--;
      }
    },
    nextMonth() {
      if (this.currentMonth === 11) {
        this.currentYear++;
        this.currentMonth = 0;
      } else {
        this.currentMonth++;
      }
    },
    isToday(year, month, day) {
      const today = new Date();
      return (
        today.getFullYear() === year &&
        today.getMonth() === month &&
        today.getDate() === day
      );
    },
    isSelected(year, month, day) {
      if (!this.selectedDate) return false;
      return (
        this.selectedDate.getFullYear() === year &&
        this.selectedDate.getMonth() === month &&
        this.selectedDate.getDate() === day
      );
    },
    selectDate(day) {
      this.selectedDate = new Date(this.currentYear, this.currentMonth, day);
      const isoDate = this.selectedDate.toISOString().split('T')[0];
      this.$emit('date-selected', isoDate);
    }
  }
};
</script>

<style scoped>
.calendar {
  font-family: Arial, sans-serif;
  border: 1px solid #ccc;
  padding: 16px;
  display: inline-block;
  background: white;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

.calendar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.calendar-header button {
  background: #f5f5f5;
  border: 1px solid #ddd;
  padding: 4px 10px;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

.calendar-header button:hover {
  background: #e0e0e0;
}

.weekdays {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  text-align: center;
  font-weight: bold;
  margin-bottom: 8px;
  color: #555;
}

.weekday {
  padding: 6px 0;
}

.days {
  display: grid;
  grid-template-columns: repeat(7, 1fr);
  gap: 2px;
}

.day {
  width: 36px;
  height: 36px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  border-radius: 4px;
  transition: background 0.2s;
}

.day:hover:not(.empty) {
  background-color: #f0f0f0;
}

.day.today {
  background-color: #e3f2fd;
  font-weight: bold;
  border: 1px solid #2196f3;
}

.day.selected {
  background-color: #1976d2;
  color: white;
  font-weight: bold;
}

.day.empty {
  visibility: hidden;
}
</style>