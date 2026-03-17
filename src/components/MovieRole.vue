<script setup>
import { defineProps } from 'vue';
import MovieRoleImages from "@/data/movie-role-images.json";
const {MovieRoleContents}=defineProps(['MovieRoleContents']);
</script>

<template>
    <div id="movie-role">
        <div class="movie-role-ctn">
            <div id="movie-role-ctn-table-ctn">
                <table class="movie-role-table">
                    <tr>
                        <th>
                            Movie title
                        </th>
                        <th>
                            role
                        </th>
                    </tr>
                    <tr 
                        class="table-row-list" 
                        v-for="MovieRoleContent in MovieRoleContents" 
                        :key="MovieRoleContent.id"
                    >
                        <td>
                            {{ MovieRoleContent.movieTitle }}
                        </td>
                        <td>
                            {{ MovieRoleContent.role }}
                        </td>
                    </tr>
                </table>
            </div>
            <div id="movie-role-ctn-img-ctn">
                <div 
                    class="movie-role-ctn-img-ctn-main"
                    v-for="MovieRoleImage in MovieRoleImages"
                    :key="MovieRoleImage.id"
                >
                    <img :src="MovieRoleImage.imgSrc" :alt="MovieRoleImage.imgAlt">
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
#movie-role{
    margin:2vh 0 2vh 6vh;
}
.movie-role-ctn{
    display:flex;
    flex-direction: row;
    justify-content:space-between;
    gap: 3vh;
}
#movie-role-ctn-table-ctn{
    width: 50%;
}
.movie-role-table{
    border: 2px solid #000000;
    text-align: left;
    table-layout: auto;
    border-collapse: collapse;
}
.movie-role-table{
    font-size: 2vh;
}
.movie-role-table tr th, .movie-role-table tr td{
    border: 2px solid #000000;
    padding: 1vh 4vh;
}
.movie-role-table tr th, .movie-role-table tr td:first-child{
    font-weight: bold;
}
.movie-role-table tr th{
    font-size: 4vh;
    text-transform: uppercase;
    background-color: #3c241579;
    color: #000000;
}
.movie-role-table tr td{
    text-transform: capitalize;
}
#movie-role-ctn-img-ctn{
    display: grid;
    background-color: #BBBDBF;
}
.movie-role-ctn-img-ctn-main img{
    width:30vh;
    height:40vh;
}
.movie-role-ctn-img-ctn-main:hover{
    border: 0.4vh solid #FFF100;
    transform:scale(1.02);
    transition: all .4s;
}
.movie-role-ctn-img-ctn-main:nth-child(1){
    grid-column: span 3;
    grid-row:1;
    width: 90vh;
    height: 60vh;
}
.movie-role-ctn-img-ctn-main:nth-child(1) img{
    width: 100%;
    aspect-ratio: 1/1;
    object-fit: fill;
    display: block;
    height: 100%;
}
.movie-role-ctn-img-ctn-main:nth-child(2), .movie-role-ctn-img-ctn-main:nth-child(5){
    grid-column: 1;
}
.movie-role-ctn-img-ctn-main:nth-child(3), .movie-role-ctn-img-ctn-main:nth-child(6){
    grid-column: 2;
}
.movie-role-ctn-img-ctn-main:nth-child(4), .movie-role-ctn-img-ctn-main:nth-child(7){
    grid-column: 3;
}
.movie-role-ctn-img-ctn-main:nth-child(2), .movie-role-ctn-img-ctn-main:nth-child(3), .movie-role-ctn-img-ctn-main:nth-child(4){
    grid-row: 2;
}
.movie-role-ctn-img-ctn-main:nth-child(5), .movie-role-ctn-img-ctn-main:nth-child(6), .movie-role-ctn-img-ctn-main:nth-child(7){
    grid-row: 3;
}

@media screen and (max-width: 1024px){
    #movie-role{
        margin:2vh 6vh;
        background-color: #ffffff8e;
        display:flex;
        justify-content: center;
        place-items: center;
    }
    #movie-role-ctn-img-ctn{
        display: none;
    }
    #movie-role-ctn-table-ctn{
        width: 100%;
    }
    .movie-role-table tr th, .movie-role-table tr td{
        padding: 1vh 2vh;
    }
    .movie-role-table tr th{
        font-size: 20px;
        width: 50%;
    }
    .movie-role-table{
        font-size: 16px;
    }
}
</style>