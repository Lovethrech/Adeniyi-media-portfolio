<template>
    <div class="main-intro">
        <div id="main-intro-text-ctn">
            <p id="main-intro-text-ctn-quoted-text">
                <q>
                    <b id="main-intro-text-ctn-quoted-text-bold">
                        Driven by Insight, Defined by Creativity
                    </b>
                </q>
            </p>
            <p id="main-intro-text-ctn-author-name">
                ADEBAYO ADENIYI SAMUEL
            </p>
            <p id="main-intro-text-ctn-author-skills">
                Art Director |  Videographer  | Interior decorator
            </p>
        </div>
    </div>
</template>

<style scoped>
.main-intro{
    height: 100vh;
    background-color: #3C2415;
    display: flex;
    place-items: center;
    justify-content: center;
}
#main-intro-text-ctn{
    color: #ffffff;
    width:80%;
    border-left: 4vh solid #FFF100;
    padding: 0 3vh;
    text-align: center;
}
#main-intro-text-ctn-quoted-text{
    text-transform: capitalize;
    font-size: 7vh;
}
#main-intro-text-ctn-quoted-text-bold{
    border-bottom: 0.1vh solid #ffffff;
    padding-bottom: 2vh;
}
#main-intro-text-ctn-author-name,#main-intro-text-ctn-author-skills{
    text-transform: uppercase;
} 

#main-intro-text-ctn-author-name{
    font-size: 8vh;
    margin: 3vh 0;
}
#main-intro-text-ctn-author-skills{
    font-size: 2vh;
    letter-spacing: 1vh;
}
</style>