<template>
    <!-- CARDS -->
    <div class="relative w-[280px] h-[350px]">
        <div class="w-full h-full rounded-t-lg z-10">
            <img class="w-full h-full rounded-t-lg" :src="backgroundImage" alt="Background">
        </div>
        <div class="absolute w-full h-[280px] top-[350px] bg-[#3C3E44] rounded-l-lg rounded-r-lg"></div>
        <div class="absolute" :style="{ top: characterTop, left: characterLeft }">
            <img id="img-pg" :class="characterClass" :src="characterImage" alt="Character">
        </div>
        <!-- class="w-[280px] h-[400px]" -->
        <div class="absolute flex flex-col mt-2 w-full">
            <div class="pl-2 w-full h-full">
                <h2 class="font-bold text-white text-[25px]">{{ title }}</h2>
                <p class="text-[#FBC02D] font-bold text-[18.5px] mb-[7px]">{{ description }}</p>
                <h3 class="text-white font-bold text-[18.5px]">Base Ki:</h3>
                <p class="text-[#FBC02D] font-bold text-[18.5px] mb-[12px] leading-[13px]">{{ baseKi }}</p>
                <h3 class="text-white font-bold text-[18.5px] mb-[5px]">Total Ki:</h3>
                <p class="text-[#FBC02D] font-bold text-[18.5px] mb-[12px] leading-[11px]">{{ totalKi }}</p>
                <h3 class="text-white font-bold text-[18.5px] mb-[5px]">Affiliation</h3>
                <p class="text-[#FBC02D] font-bold text-[18.5px] leading-[11px]">{{ affiliation }}</p>
            </div>
        </div>
    </div>
</template>

<script setup>
import { defineProps } from 'vue';

const props = defineProps({
    title: String,
    description: String,
    baseKi: String,
    totalKi: String,
    affiliation: String,
    backgroundImage: String,
    characterImage: String,
    characterTop: String,
    characterLeft: String,
    characterClass: String,
});
</script>

<style scoped>
/* transition: indica che stiamo definendo una transizione per gli elementi interessati.
transform 0.6s ease 0s: specifica il tipo di transizione e le sue proprietà.
transform: indica che la transizione si applica alla proprietà "transform", 
che è comunemente usata per effetti di trasformazione come rotazione, scalatura, traslazione, ecc.
0.6s: indica la durata della transizione, in questo caso 0.6 secondi, cioè la transizione durerà 0.6 secondi.
ease: indica la funzione di temporizzazione che specifica come cambierà gradualmente la velocità dell'animazione
durante il suo svolgimento. In questo caso, "ease" indica un'accelerazione graduale all'inizio e alla fine dell'animazione.
0s: specifica un eventuale ritardo prima che inizi la transizione. In questo caso, non c'è alcun ritardo, quindi la 
transizione inizia immediatamente quando viene attivata. */
#container-card #img-pg:hover {
    transform: scale(1.2);
    transition: transform 0.6s ease 0s;
    cursor: pointer;
}
</style>