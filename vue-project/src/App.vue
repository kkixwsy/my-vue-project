<script>
export default {
  name: 'App',
  data() {
    return {
      name: 'john',
      surn: 'smit'
    }
  }
}
</script>

<template>
  <div>
    <div>{{ name }}</div>
    <div>{{ surn }}</div>
  </div>
</template>