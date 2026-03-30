<template>
    <div>
        <label>Enter artists name: 
            <input v-model.lazy="artist" type="text" class="input">
        </label>
        <label>Enter albums name: 
            <input v-model.lazy="albums" type="text" class="input">
        </label>
    </div>
</template>

<script>
    export default {
        data() {
            return {
                artist: '',
                albums: ''
            }
        }
    }
</script>

<style scoped>

</style>