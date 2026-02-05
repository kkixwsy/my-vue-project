<script>
export default {
  name: 'App',
  methods: {
    showDate: function() {
      alert(new Date().toLocaleString());
    }
  }
}
</script>

<template>
  <div>
    <!-- Задание 1: По клику -->
    <button @click="showDate">Показать дату (клик)</button>
    
    <!-- Задание 2: По наведению -->
    <button @mouseenter="showDate">Показать дату (наведение)</button>
  </div>
</template>