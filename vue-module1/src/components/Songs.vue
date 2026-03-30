<template>
  <div>
    <h2>Альбоми</h2>
    <ul>
      <li v-for="songs in db.songs" :key="songs.id">
        {{ songs.title }}
      </li>
    </ul>
  </div>
</template>

<script>
    import { getDB, initDB } from "/src/load.js";
    export default {
        data() {
            return {
                db: {}
            }
        },

        mounted() {
            initDB();
            const db = getDB();
        }
    }
</script>

<style scoped>

</style>