<script setup>
import Navbar from './components/Navbar.vue';
import Main from './components/Main.vue';
import Footer from './components/Footer.vue';

</script>

<template>

  <!-- NAV + LOGO + DOCS + ABOUT + BUTTON SUPPORT US-->
  <Navbar />

  <!-- MAIN + IMG-CENTRALE + CARD + DESCRIPTION -->
  <Main />

  <Footer />
  
  <router-view></router-view>

</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
</style>
