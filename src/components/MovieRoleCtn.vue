<script setup>
import MovieRoleContents from "@/data/movie-role-contents.json";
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
            :MovieRoleContents="MovieRoleContents"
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
    width: 77vh;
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


@media screen and (max-width:1000px){
    #movie-role-ctn{
        background: url("/public/onobiren.jpeg") center/40vw no-repeat,
        url("/public/elesinOba.jpeg") top 20vh left/40vw no-repeat,
        url("/public/Ajose.jpeg") top 15vh right/30vw no-repeat,
        url("/public/talesOfRamadan.jpeg") bottom left/35vw no-repeat,
        url("/public/missingItem.jpeg") bottom right/30vw no-repeat,
        url("/public/Peppersoup.jpeg") left/25vw no-repeat,
        url("/public/whenNigeriaHappens.jpeg") right/20vw no-repeat;
    }
}
@media screen and (max-width:600px){
    #movie-role-ctn-title-ctn{
        width: 100%;
    }
}
</style>