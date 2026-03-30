<template>
  <div>
    <RequestData/>
    <Albums/>
    <Artists/>
  </div>
</template>

<script>
  import RequestData from './components/RequestData.vue'
  import Albums from './components/Albums.vue'
  import Artists from './components/Artists.vue'
  import Songs from './components/Songs.vue'
 
  export default {
    components: {
      Storage,
      RequestData,
      Artists,
      Songs
    }
  }
</script>

<style scoped>

</style>