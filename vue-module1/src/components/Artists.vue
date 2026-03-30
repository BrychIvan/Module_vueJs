<template>
  <div>
    <h2>Групи</h2>
    <ul>
      <li v-for="artist in db.artists" :key="artist.id">
        {{ artist.name }}
      </li>
    </ul>
  </div>
</template>

<script>
    export default {
        data() {
            return {
                db: {}
            }
        },

        created() {
        this.db = JSON.parse(localStorage.getItem("musicDB"));
        }
    }
</script>

<style scoped>

</style>