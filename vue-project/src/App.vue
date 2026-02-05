<script>
export default {
  name: 'App',
  data() {
    return {
      text: 'начальное значение'
    }
  },
  methods: {
    change1: function() {
      this.text = 'первое значение';
    },
    change2: function() {
      this.text = 'второе значение';
    }
  }
}
</script>

<template>
  <!-- Задание 1: Вывод свойства в абзаце -->
  <p>{{ text }}</p>
  
  <!-- Задание 2: Кнопка для изменения текста -->
  <button @click="change1">Изменить текст</button>
  
  <!-- Задание 3: Две кнопки для разных значений -->
  <button @click="change1">Первый текст</button>
  <button @click="change2">Второй текст</button>
</template>