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
    color: brown;
}
#intro-main-ctn-second-text{
    text-transform: uppercase;
    text-align: center;
    font-size: 18vh;
    color: #ffffff;
    background-color: purple;
    border-bottom: 2vh  rgba(128, 0, 128, 0.384); 
    border-bottom-style: groove;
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
    .hero-intro{
        flex-direction: row;
        justify-content: center;
        place-items: center;
        background-color: indigo;
        transform: rotate(-90deg);
        height: 50%;
    }
    .intro-main-ctn{
        width: 60%;
        height: 100%;
        margin: 0;
    }
    #into-main-ctn-first-text{
        font-size: 8vw;
        height: 8vw;
    }
    #intro-main-ctn-second-text{
        font-size: 10vw;
    }
}
</style>