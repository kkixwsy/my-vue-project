<script>
export default {
  name: 'App',
  methods: {
    // Задание 1: Вспомогательный метод
    getDayName: function(dayNumber) {
      const days = ['Воскресенье', 'Понедельник', 'Вторник', 'Среда', 'Четверг', 'Пятница', 'Суббота'];
      return days[dayNumber];
    },
    
    // Задание 2: Основной метод
    showCurrentDay: function() {
      const today = new Date();
      const dayNumber = today.getDay();
      const dayName = this.getDayName(dayNumber);
      alert(dayName);
    }
  }
}
</script>

<template>
  {{ showCurrentDay() }}
</template>