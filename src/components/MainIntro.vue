<template>
    <section class="main-intro">
        <div id="main-intro-text-ctn">
            <p id="main-intro-text-ctn-quoted-text">
                <q>
                    Driven by Insight, Defined by Creativity
                </q>
            </p>
            <hr>
            <p id="main-intro-text-ctn-author-name">
                ADEBAYO ADENIYI SAMUEL
            </p>
            <p id="main-intro-text-ctn-author-skills">
                Art Director |  Videographer  | Interior decorator
            </p>
        </div>
    </section>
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
    width:  60%;
    border-left: 2vh solid #FFF100;
    padding:  3vh 3vh 0  ;
    text-align: center;
}
#main-intro-text-ctn-quoted-text, #main-intro-text-ctn-author-name,#main-intro-text-ctn-author-skills{
    text-transform: uppercase;
}
#main-intro-text-ctn-quoted-text{
    text-transform: capitalize;
    font-size:  5vh;
    font-family: "Train One", system-ui;
    font-weight: 800;
    font-style: normal;
    margin-bottom: 3vh;
}
#main-intro-text-ctn-author-name{
    font-size: 5vh;
    margin: 3vh 0;
    font-family: "Work Sans", sans-serif;
    font-optical-sizing: auto;
    font-weight: 800;
}
#main-intro-text-ctn-author-skills{
    font-size: 1.4vh;
    letter-spacing: 1vh;
    font-family: "Work Sans", sans-serif;
    font-optical-sizing: auto;
}

@media screen and (max-width: 950px){
    #main-intro-text-ctn{
        width: 80%;
    }
    #main-intro-text-ctn-quoted-text{
        font-size:  5.5vw;
        margin-bottom: 3vw;
        line-height: 4vh;
    }
    #main-intro-text-ctn-author-name{
        font-size: 5.5vw;
        margin: 3vh 0;
        line-height: 4vh;
    }
    #main-intro-text-ctn-author-skills{
        font-size: 2.6vw;
        letter-spacing: 1vh;
        line-height: 3vh;
    }
}
</style>