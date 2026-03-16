<script setup>
import MovieRolePartOneContents from "@/data/movie-role-partOne-contents.json";
import MovieRolePartTwoContents from "@/data/movie-role-partTwo-contents.json";
import MovieRole from "@/components/MovieRole.vue";
</script>

<template>
    <section id="movie-role-ctn">
        <MovieRole
            :MovieRoleContents="MovieRolePartOneContents"
        >
        </MovieRole>
        <hr/>
        <MovieRole
            :MovieRoleContents="MovieRolePartTwoContents"
        >
        </MovieRole>
    </section>
</template>

<style scoped>
#movie-role-ctn{
    width: 100%;
    min-height: 100vh;
    padding: 3vh 6vh 3v;
    display:flex;
    flex-direction: column;
    gap: 6vh;
}
</style>