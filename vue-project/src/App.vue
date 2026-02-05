<script>
export default {
  name: 'App',
  data() {
    return {
      
    }
  },
  methods: {
    showDate: function() {
      const now = new Date();
      alert('Текущая дата и время: ' + now.toLocaleString());
    }
  }
}
</script>

<template>
  <div>
    {{ showDate() }}
  </div>
</template>