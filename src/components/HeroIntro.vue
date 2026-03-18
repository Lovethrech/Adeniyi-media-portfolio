<template>
    <header class="hero-intro">
        <div class="intro-main-ctn">
            <div class="intro-mini-ctn">
                <p id="into-main-ctn-first-text">
                    My
                </p>
                <p id="intro-main-ctn-second-text">
                    portfolio
                </p>
            </div>
        </div>
    </header>
</template>

<style scoped>
.hero-intro{
    background: url("/public/onobiren.jpeg") center/auto no-repeat;
    background-size: cover;
    height: 100vh;
    width: 100%;
}
.intro-main-ctn{
    width: 100%;
    height: 100%;
    background-color: #000000c9;
    display: flex;
    flex-direction: column;
    justify-content: end;
    padding-bottom: 6vh;
}
.intro-mini-ctn{
    width: 60%;
    margin: 0 auto;
}
#into-main-ctn-first-text{
    font-size: 12vh;
    color: #aaa6a6;
    font-family: "Tangerine", cursive;
    font-weight: 700;
    font-style: normal;
}
#intro-main-ctn-second-text{
    text-transform: uppercase;
    text-align: center;
    font-size: 18vh;
    color: #ffffff;
    background-color: #3C2415;
    font-family: "Bodoni Moda SC", serif;
    font-optical-sizing: auto;
    font-weight: 700;
    font-style: normal;
    border-top: 0.5vh inset #0000008c;
    border-bottom: 1vh outset #00000063;
}

@media screen and (max-width: 1475px) and (min-width: 851px) {
    .intro-mini-ctn{
        width: 70%;
        margin: 0 auto;
    }
    #into-main-ctn-first-text{
        font-size: 8vw;
    }
    #intro-main-ctn-second-text{
        font-size: 10vw;
    }
}
@media screen and (max-width: 850px) {
    .intro-mini-ctn{
        width: 80%;
        margin: 0 auto;
    }
    #into-main-ctn-first-text{
        font-size: 10vw;
    }
    #intro-main-ctn-second-text{
        font-size: 13vw;
    }
}
</style>