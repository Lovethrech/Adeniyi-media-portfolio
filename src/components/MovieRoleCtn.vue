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
    font-family: "Bodoni Moda SC", serif;
    font-optical-sizing: auto;
    font-weight: 700;
    font-style: normal;
    border-left: 1vh solid #FFF100;
    padding-left: 1vh;
}


@media screen and (max-width:1024px) and (min-width:451px){
    #movie-role-ctn-title-ctn{
        padding: 1vh 3vh;
    }
    #movie-role-ctn-title{
        font-size: 20px;
    }
    #movie-role-ctn{
        background: url("/public/onobiren.jpeg") center/40vh no-repeat,
        url("/public/elesinOba.jpeg") top 20vh left/40vh no-repeat,
        url("/public/Ajose.jpeg") top 15vh right/30vh no-repeat,
        url("/public/talesOfRamadan.jpeg") bottom left/35vh no-repeat,
        url("/public/missingItem.jpeg") bottom right/30vh no-repeat,
        url("/public/Peppersoup.jpeg") left/25vh no-repeat,
        url("/public/whenNigeriaHappens.jpeg") right/20vh no-repeat;
    }
    #movie-role-ctn-title-ctn{
        width: 100%;
    }
}
@media screen and (max-width:450px){
    #movie-role-ctn-title-ctn{
        padding: 1vh 3vh;
    }
    #movie-role-ctn{
        background: url("/public/onobiren.jpeg") center/30vh no-repeat,
        url("/public/elesinOba.jpeg") top 20vh left/30vh no-repeat,
        url("/public/Ajose.jpeg") top 40vh right/20vh no-repeat,
        url("/public/talesOfRamadan.jpeg") bottom left/30vh no-repeat,
        url("/public/missingItem.jpeg") bottom right/30vh no-repeat,
        url("/public/Peppersoup.jpeg") left top 50vh/15vh no-repeat,
        url("/public/whenNigeriaHappens.jpeg") right bottom 46vh/15vh no-repeat;
    }
    #movie-role-ctn-title-ctn{
        width: 100%;
    }
}

</style>