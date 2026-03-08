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
    width: 50%;
    margin: 0 auto;
}
#into-main-ctn-first-text{
    font-size: 10vh;
    height:8vh;
}
#intro-main-ctn-second-text{
    text-transform: uppercase;
    font-size: 16vh;
    background-color: purple;
}
</style>