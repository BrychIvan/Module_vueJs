<template>
  <div>
    <h2>Альбоми</h2>
    <ul>
      <li v-for="albums in db.albums" :key="albums.id">
        {{ albums.title }}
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