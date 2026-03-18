<template>
    <header class="hero-intro">
        <div class="intro-main-ctn">
            <p id="into-main-ctn-first-text">
                My
            </p>
            <p id="intro-main-ctn-second-text">
                portfolio
            </p>
        </div>
    </header>
</template>

<style scoped>
.hero-intro{
    background: url("/public/onobiren.jpeg") center/40vh no-repeat,
            url("/public/elesinOba.jpeg") top 20vh left/40vh no-repeat,
            url("/public/Ajose.jpeg") top 15vh right/30vh no-repeat,
            url("/public/talesOfRamadan.jpeg") bottom left/35vh no-repeat,
            url("/public/missingItem.jpeg") bottom right/30vh no-repeat,
            url("/public/Peppersoup.jpeg") left/25vh no-repeat,
            url("/public/whenNigeriaHappens.jpeg") right/20vh no-repeat;
    height: 100vh;
    width: 100%;
    display: flex;
    flex-direction: column;
    justify-content: end;
    padding-bottom: 6vh;
}
.intro-main-ctn{
    width: 60%;
    margin: 0 auto;
}
#into-main-ctn-first-text{
    font-size: 12vh;
    height: 10vh;
    color: #3C2415;
}
#intro-main-ctn-second-text{
    text-transform: uppercase;
    text-align: center;
    font-size: 18vh;
    color: #ffffff;
    background-color: #3C2415;
    border-top: 1vh groove #BBBDBF; 
    border-bottom: 1vh groove #BBBDBF; 
}

@media screen and (max-width: 1475px) and (min-width: 851px) {
    #into-main-ctn-first-text{
        font-size: 8vw;
        height: 8vw;
    }
    #intro-main-ctn-second-text{
        font-size: 10vw;
    }
}
@media screen and (max-width: 850px) {
    #into-main-ctn-first-text{
        font-size: 8vw;
        height: 8vw;
    }
    #intro-main-ctn-second-text{
        font-size: 10vw;
    }
}
</style>