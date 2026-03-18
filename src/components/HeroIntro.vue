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
    background-color: #000000a8;
    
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