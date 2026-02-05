<script>
export default {
  name: 'App',
  data() {
    return {
      num: 5,
      num1: 1,
      num2: 2, 
      num3: 3
    }
  }
}
</script>

<template>
  <div>
    <!-- Задание 1 -->
    <div>Квадрат {{ num }}: {{ num * num }}</div>
    
    <!-- Задание 2 -->
    <div>Сумма {{ num1 }}, {{ num2 }}, {{ num3 }}: {{ num1 + num2 + num3 }}</div>
  </div>
</template>