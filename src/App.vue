
<template>
  <div id="app">
    <h1>Календарь</h1>
    <AppCalendar @date-selected="onDateSelected" />
    <p v-if="selectedDate">Выбрано: {{ selectedDate }}</p>
  </div>
</template>

<script>
import AppCalendar from './components/AppCalendar.vue';

export default {
  name: 'App',
  components: {
    AppCalendar
  },
  data() {
    return {
      selectedDate: null
    };
  },
  methods: {
    onDateSelected(date) {
      this.selectedDate = date;
    }
  }
};
</script>