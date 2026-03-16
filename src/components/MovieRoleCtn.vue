<script setup>
import MovieRolePartOneContents from "@/data/movie-role-partOne-contents.json";
import MovieRolePartTwoContents from "@/data/movie-role-partTwo-contents.json";
import MovieRole from "@/components/MovieRole.vue";
</script>

<template>
    <section id="movie-role-ctn">
        <div id="movie-role-ctn-title-ctn">
            <p id="movie-role-ctn-title">
                featured movies and assigned roles
            </p>
        </div>     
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
    padding: 8vh 0 3vh;
    display:flex;
    flex-direction: column;
    gap: 6vh;
}
#movie-role-ctn-title-ctn{
    width: 50vh;
    background-color: #3C2415;
    padding: 1vh 2vh 1vh 6vh;
}
#movie-role-ctn-title{
    text-transform: uppercase;
    color: #ffffff;
    font-size: 3vh;
    border-left: 1vh solid #FFF100;
    padding-left: 1vh;
}
</style>