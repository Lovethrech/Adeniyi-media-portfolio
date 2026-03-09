<template>
    <div class="about">
        <div class="about-main-ctn">
            <div id="about-title-ctn">
                <p id="about-title-ctn-name">
                    about
                </p>
            </div>
            <div id="about-mini-ctn">
                <div id="about-mini-ctn-text-ctn">
                    <p id="about-mini-ctn-text-ctn-desc">
                        I am <b id="about-mini-ctn-text-ctn-desc-author">Adebayo Adeniyi Samuel</b>, a creative Art Director and Production Designer 
                        with extensive experience bringing stories to life through compelling set design, 
                        props, and visual storytelling. My career spans across feature films, short films, 
                        TV commercials, and campaign projects where I have taken on diverse roles 
                        including Art Director, Assistant Art Director, Props Master, Set Dresser, and Set Standby
                    </p>
                </div>
                <div id="about-mini-ctn-img-ctn">

                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.about{
    width: 100%;
    height: 100vh;
    display:flex;
    place-items: center;
    justify-content: center;
    padding: 3vh 0;
}
.about-main-ctn{
    width:100%;
    background-color: orange;
}
#about-title-ctn{
    width: 10%;
    background-color: #3C2415;
    padding: 1vh 2vh;
}
#about-title-ctn-name{
    text-transform: uppercase;
    color: #ffffff;
    font-size: 3vh;
    border-left: 1vh solid #FFF100;
    padding-left: 1vh;
}
#about-mini-ctn{
    display: flex;
    flex-direction: row;
}
#about-mini-ctn-text-ctn-desc{
    color: #ffffff;
}
#about-mini-ctn-img-ctn{
    width: 30%;
    height:40vh;
    background-color: lightsalmon;
}
</style>