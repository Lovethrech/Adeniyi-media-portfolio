<script setup>
import HeroIntro from '@/components/HeroIntro.vue';
import MainIntro from '@/components/MainIntro.vue';
import About from '@/components/About.vue';
import MovieRoleCtn from '@/components/MovieRoleCtn.vue';
import Footer from '@/components/Footer.vue';
</script>

<template>
    <HeroIntro></HeroIntro>
    <main>
        <MainIntro></MainIntro>
        <About></About>
        <MovieRoleCtn></MovieRoleCtn>
    </main>
    <Footer></Footer>
</template>