<script>
export default {
  name: 'App',
  methods: {
    // Задание 1: Метод для квадрата числа
    showSquare: function(num) {
      alert(num * num);
    }
  }
}
</script>

<template>
  <div>
    <!-- Задание 2: Две кнопки -->
    <button @click="showSquare(2)">Квадрат числа 2</button>
    <button @click="showSquare(3)">Квадрат числа 3</button>
  </div>
</template>