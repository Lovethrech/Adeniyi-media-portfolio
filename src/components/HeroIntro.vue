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
</style>