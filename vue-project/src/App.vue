<script>
export default {
  name: 'App',
  data() {
    return {
      items: ['a', 'b', 'c', 'd', 'e']
    }
  },
  methods: {
    // Задание 1
    addItem: function() {
      this.items.push('новый');
    },
    // Задание 2
    removeFirst: function() {
      this.items.shift();
    },
    // Задание 3
    removeLast: function() {
      this.items.pop();
    },
    // Задание 4
    removeSecondLast: function() {
      if (this.items.length >= 2) {
        this.items.splice(this.items.length - 2, 1);
      }
    },
    // Задание 5
    sortItems: function() {
      this.items.sort();
    },
    // Задание 6
    reverseItems: function() {
      this.items.reverse();
    }
  }
}
</script>

<template>
  <ul>
    <li v-for="item in items" :key="item">{{ item }}</li>
  </ul>
  
  <button @click="addItem">Добавить в конец</button>
  <button @click="removeFirst">Удалить первый</button>
  <button @click="removeLast">Удалить последний</button>
  <button @click="removeSecondLast">Удалить предпоследний</button>
  <button @click="sortItems">Сортировать</button>
  <button @click="reverseItems">Обратный порядок</button>
</template>