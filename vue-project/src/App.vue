<script>
export default {
  name: 'App',
  data() {
    return {
      num1: 1,
      num2: 2
    }
  },
  methods: {
    showSum: function() {
      alert(this.num1 + this.num2);
    }
  }
}
</script>

<template>
  {{ showSum() }}
</template>