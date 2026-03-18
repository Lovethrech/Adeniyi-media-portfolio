<template>
    <section class="about">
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
                        <br/>
                        <br>
                        With a strong eye for detail and a passion for storytelling, I specialize in designing immersive 
                        environments that enhance narrative impact while ensuring seamless collaboration with directors, 
                        producers, and creative teams. My versatility and commitment allow me to adapt to any production 
                        scale, delivering both creative direction and technical execution that leave a lasting impression.
                    </p>
                    <div class="about-mini-ctn-text-ctn-contact-btn-ctn">
                        <a href="https://wa.me/2348065986763" id="about-mini-ctn-text-btn-link">
                            <button class="about-mini-ctn-text-btn">
                                Contact me
                            </button>
                        </a>
                    </div>
                </div>
                <div id="about-mini-ctn-img-and-author-name-ctn">
                    <div id="about-mini-ctn-img-ctn">
                    </div>
                    <br/>
                    <p id="about-mini-ctn-author-ctn">
                        Adebayo Adeniyi Samuel
                    </p>
                </div>
                
            </div>
        </div>
    </section>
</template>

<style scoped>
.about{
    width: 100%;
    min-height: 100vh;
    display:flex;
    place-items: center;
    justify-content: center;
    padding: 7vh 0;
}
.about-main-ctn{
    width:100%;
}
#about-title-ctn{
    width: 24vh;
    background-color: #3C2415;
    padding: 1vh 6vh;
}
#about-title-ctn-name{
    text-transform: uppercase;
    color: #ffffff;
    font-size: 3.6vh;
    font-family: "Bodoni Moda SC", serif;
    font-optical-sizing: auto;
    font-weight: 700;
    font-style: normal;
    border-left: 1vh solid #FFF100;
    padding-left: 1vh;
}
#about-mini-ctn{
    display: flex;
    flex-direction: row;
    gap: 4vh;
    margin: 4vh 6vh;
}
#about-mini-ctn-text-ctn{
    width: 60%;
}
#about-mini-ctn-text-ctn-desc{
    color: #000000;
    font-size: 2vh;
    font-family: "Work Sans", sans-serif;
    font-optical-sizing: auto;
    line-height: 5vh;
    margin-bottom: 3vh;
}
.about-mini-ctn-text-btn{
    font-family: "Work Sans", sans-serif;
    font-optical-sizing: auto;
    background:transparent;
    color: #3C2415;
    font-size: 1.8vh;
    padding: 1vh 6vh;
    border: 0.2vh solid #3C2415;
}
.about-mini-ctn-text-btn:hover{
    cursor: pointer;
    background-color: #3C2415;
    color: #ffffff;
    transform: scaleX(0.98);
    transition: all .2s;
}
#about-mini-ctn-img-and-author-name-ctn{
    width: 40%;
}
#about-mini-ctn-img-ctn{
    width: 100%;
    height: 60vh;
    background: url("/public/userProfile.jpg") top/500px no-repeat;
}
#about-mini-ctn-author-ctn{
    font-size: 3vh;
    font-family: "Work Sans", sans-serif;
    font-optical-sizing: auto;
    font-weight: 800;
    text-align: center;
}

@media screen and (max-width: 1024px) {
    #about-mini-ctn{
        flex-direction: column-reverse;
        margin: 4vh 3vh;
    }
    #about-mini-ctn-text-ctn{
        width: 100%;
        text-align: justify;
    }
    #about-mini-ctn-text-ctn-desc{
        font-size: 2vh;
        line-height: 3.4vh;
        margin-bottom: 3vh;
    }
    .about-mini-ctn-text-btn{
        font-size: 1.6vh;
        width: 100%;
    }
    #about-mini-ctn-img-and-author-name-ctn{
        width: 100%;
        margin: 0 auto;
    }
    #about-mini-ctn-img-ctn{
        height: 40vh;
    }
    #about-title-ctn{
        padding: 1vh 3vh;
    }
    #about-mini-ctn-author-ctn{
        font-size: 30px;
        text-align: center;
    }
}
</style>