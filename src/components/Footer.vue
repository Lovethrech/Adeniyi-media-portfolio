<template>
    <footer id="footer">
        <div id="footer-main-ctn">
            <p id="footer-main-ctn-text">
                Thank you
            </p>
        </div>
    </footer>
</template>

<style scoped>
footer#footer{
    width: 100%;
    height: 40vh;
    background-color: #3C2415;
    color: #ffffff;
    display: flex;
    justify-content: center;
    place-items: center;
    border-top: 0.6vh groove #ffffff;
}
#footer-main-ctn-text{
    font-size: 18vh;
    font-family: "Tangerine", cursive;
    font-weight: 700;
    font-style: normal;
}

@media screen and (max-width: 1000px){
    #footer-main-ctn-text{
        font-size: 17vw;
    }
}
</style>