<script setup>
import MovieRolePartOneContents from "@/data/movie-role-partOne-contents.json";
import MovieRole from "@/components/MovieRole.vue";
</script>

<template>
    <section id="movie-role-ctn">
        <MovieRole
            :MovieRolePartOneContents="MovieRolePartOneContents"
        >
        </MovieRole>
    </section>
</template>

<style scoped>
#movie-role-ctn{
    width: 100%;
    min-height: 100vh;
    background-color: pink;
    padding: 3vh 6vh;
}
</style>