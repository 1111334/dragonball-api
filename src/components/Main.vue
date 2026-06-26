<script setup>
// const API_URL = 'https://www.dragonball-api.com/api';
import Cards from './Cards.vue';

const cards = [
    {
        title: "Goku",
        description: "Saiyan - Male",
        baseKi: "60.000.000",
        totalKi: "90 Septillion",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/goku_normal.webp",
        characterTop: "-20px",
        characterLeft: "50px",
        characterClass: "w-[180px] h-[400px]"
    },
    {
        title: "Vegeta",
        description: "Saiyan - Male",
        baseKi: "54.000.000",
        totalKi: "19.84 Septillion",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/vegeta_normal.webp",
        characterTop: "-20px",
        characterLeft: "50px",
        characterClass: "w-[180px] h-[400px]"
    },
    {
        title: "Piccolo",
        description: "Namekian - Male",
        baseKi: "2.000.000",
        totalKi: "500.000.000",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/picolo_normal.webp",
        characterTop: "-20px",
        characterLeft: "10px",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Bulma",
        description: "Human - Female",
        baseKi: "0",
        totalKi: "0",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/bulma.webp",
        characterTop: "-20px",
        characterLeft: "70px",
        characterClass: "w-[130px] h-[400px]"
    },
    {
        title: "Freezer",
        description: "Frieza Race - Male",
        baseKi: "530.000",
        totalKi: "52.71 Septillion",
        affiliation: "Army of Frieza",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Freezer.webp",
        characterTop: "-20px",
        characterLeft: "15px",
        characterClass: "w-[250px] h-[400px]"
    },
    {
        title: "Zarbon",
        description: "Frieza Race - Male",
        baseKi: "20.000",
        totalKi: "30.000",
        affiliation: "Army of Frieza",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/zarbon.webp",
        characterTop: "-20px",
        characterLeft: "33px",
        characterClass: "w-[220px] h-[400px]"
    },
    {
        title: "Dodoria",
        description: "Frieza Race - Male",
        baseKi: "18.000",
        totalKi: "20.000",
        affiliation: "Army of Frieza",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/dodoria.webp",
        characterTop: "12px",
        characterLeft: "5px",
        characterClass: "w-[280px] h-[320px]"
    },
    {
        title: "Ginyu",
        description: "Frieza Race - Male",
        baseKi: "9.000",
        totalKi: "25.000",
        affiliation: "Army of Frieza",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/ginyu.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Cell",
        description: "Android - Male",
        baseKi: "250.000.000",
        totalKi: "5 Billion",
        affiliation: "Freelancer",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/celula.webp",
        characterTop: "-20px",
        characterLeft: "50px",
        characterClass: "w-[200px] h-[400px]"
    },
    {
        title: "Gohan",
        description: "Sayan - Male",
        baseKi: "45.000.000",
        totalKi: "40 septillion",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/gohan.webp",
        characterTop: "-2px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[360px]"
    },
    {
        title: "Krillin",
        description: "Human - Male",
        baseKi: "1.000.000",
        totalKi: "1 Billion",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Krilin_Universo7.webp",
        characterTop: "-20px",
        characterLeft: "30px",
        characterClass: "w-[220px] h-[400px]"
    },
    {
        title: "Tenshinhan",
        description: "Human - Male",
        baseKi: "2.400.000",
        totalKi: "80.000.000",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Tenshinhan_Universo7.webp",
        characterTop: "-20px",
        characterLeft: "50px",
        characterClass: "w-[180px] h-[400px]"
    },
    {
        title: "Yamcha",
        description: "Human - Male",
        baseKi: "1.980.000",
        totalKi: "4.000.000",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Final_Yamcha.webp",
        characterTop: "-30px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Chi-Chi",
        description: "Human - Female",
        baseKi: "0",
        totalKi: "0",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/ChiChi_DBS.webp",
        characterTop: "-20px",
        characterLeft: "80px",
        characterClass: "w-[130px] h-[400px]"
    },
    {
        title: "Gotenks",
        description: "Sayan - Male",
        baseKi: "65.600.000",
        totalKi: "34.8 Billion",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Gotenks_Artwork.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Trunks",
        description: "Sayan - Male",
        baseKi: "50.000.000",
        totalKi: "37.4 septillion",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Trunks_Buu_Artwork.webp",
        characterTop: "-20px",
        characterLeft: "40px",
        characterClass: "w-[200px] h-[400px]"
    },
    {
        title: "Master Roshi",
        description: "Human - Male",
        baseKi: "500.000",
        totalKi: "350.000.000",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/roshi.webp",
        characterTop: "-20px",
        characterLeft: "25px",
        characterClass: "w-[220px] h-[400px]"
    },
    {
        title: "Bardock",
        description: "Sayan - Male",
        baseKi: "450.000",
        totalKi: "180.000.000",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Bardock_Artwork.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Launch",
        description: "Human - Female",
        baseKi: "0",
        totalKi: "0",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Lunch_traje_de_sirvienta_en_el_manga.webp",
        characterTop: "-20px",
        characterLeft: "40px",
        characterClass: "w-[230px] h-[400px]"
    },
    {
        title: "Mr. Satan",
        description: "Human - Male",
        baseKi: "450",
        totalKi: "5.000",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Mr_Satan_DBSuper.webp",
        characterTop: "-20px",
        characterLeft: "30px",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Dende",
        description: "Namekian - Male",
        baseKi: "3.200",
        totalKi: "3.200",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Dende_Artwork.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Android 17",
        description: "Android - Male",
        baseKi: "320.000.000",
        totalKi: "40 Quintillion",
        affiliation: "Villain",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/17_Artwork.webp",
        characterTop: "-30px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Android 16",
        description: "Android - Male",
        baseKi: "440.000.000",
        totalKi: "440.000.000",
        affiliation: "Villain",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Androide_16.webp",
        characterTop: "-30px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Android 19",
        description: "Android - Male",
        baseKi: "122.000.000",
        totalKi: "160.000.000",
        affiliation: "Villain",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Android19.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Android 20 (Dr. Gero)",
        description: "Android - Male",
        baseKi: "128.000.000",
        totalKi: "158.100.000",
        affiliation: "Villain",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Dr._Gero%20nadroide%2020.webp",
        characterTop: "-20px",
        characterLeft: "35px",
        characterClass: "w-[200px] h-[400px]"
    },
    {
        title: "Android 13",
        description: "Android - Male",
        baseKi: "195.000.000",
        totalKi: "562.500.000",
        affiliation: "Villain",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Androide13normal.webp",
        characterTop: "-10px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[380px]"
    },
    {
        title: "Android 14",
        description: "Android - Male",
        baseKi: "192.500.000",
        totalKi: "192.500.000",
        affiliation: "Villain",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/14Dokkan.webp",
        characterTop: "-15px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[380px]"
    },
    {
        title: "Android 15",
        description: "Android - Male",
        baseKi: "175.000.000",
        totalKi: "175.000.000",
        affiliation: "Villain",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/15Dokkan.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Nail",
        description: "Namekian - Male",
        baseKi: "42.000",
        totalKi: "42.000",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Nail_Artwork.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Raditz",
        description: "Sayan - Male",
        baseKi: "1.500",
        totalKi: "1.500",
        affiliation: "Army of Frieza",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Raditz_artwork_Dokkan.webp",
        characterTop: "-20px",
        characterLeft: "30px",
        characterClass: "w-[220px] h-[400px]"
    },
    {
        title: "Babidi",
        description: "Majin - Male",
        baseKi: "0",
        totalKi: "0",
        affiliation: "Villain",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Babidi_Artwork.webp",
        characterTop: "-20px",
        characterLeft: "10px",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Majin Buu",
        description: "Majin - Male",
        baseKi: "8 Billion",
        totalKi: "100 trillion",
        affiliation: "Villain",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/BuuGordo_Universo7.webp",
        characterTop: "-1px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[360px]"
    },
    {
        title: "Bills",
        description: "God - Male",
        baseKi: "102 Billion",
        totalKi: "100 septillion",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Beerus_DBS_Broly_Artwork.webp",
        characterTop: "-20px",
        characterLeft: "25px",
        characterClass: "w-[220px] h-[400px]"
    },
    {
        title: "Whis",
        description: "Angel - Male",
        baseKi: "15 septillion",
        totalKi: "110 septillion",
        affiliation: "Assistant of Beerus",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Whis_DBS_Broly_Artwork.webp",
        characterTop: "-20px",
        characterLeft: "30px",
        characterClass: "w-[180px] h-[400px]"
    },
    {
        title: "Zeno",
        description: "Unknown - Male",
        baseKi: "500 septillion",
        totalKi: "500 septillion",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Zeno_Artwork.webp",
        characterTop: "-10px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[370px]"
    },
    {
        title: "Kibito-shin",
        description: "God - Male",
        baseKi: "3.2 Billion",
        totalKi: "3.2 Billion",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Kibito_shin_Artwork.webp",
        characterTop: "-23px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[390px]"
    },
    {
        title: "Jiren",
        description: "Jiren Race - Male",
        baseKi: "121 Quintillion",
        totalKi: "12.1 Septillion",
        affiliation: "Pride Troopers",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Jiren.webp",
        characterTop: "-20px",
        characterLeft: "50px",
        characterClass: "w-[180px] h-[400px]"
    },
    {
        title: "Toppo",
        description: "God - Male",
        baseKi: "99 Quadrillion",
        totalKi: "7.5 Sextillion",
        affiliation: "Pride Troopers",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Toppo.webp",
        characterTop: "20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[320px]"
    },
    {
        title: "Dyspo",
        description: "God - Male",
        baseKi: "50 Trillion",
        totalKi: "150 Quintillion",
        affiliation: "Pride Troopers",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Dispo_render.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Marcarita",
        description: "Angel - Female",
        baseKi: "10 Septillion",
        totalKi: "99.5 Septillion",
        affiliation: "Assistant of Vermoud",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Marcarita.webp",
        characterTop: "-20px",
        characterLeft: "50px",
        characterClass: "w-[180px] h-[400px]"
    },
    {
        title: "Vermoudh",
        description: "God - Male",
        baseKi: "9.9 Septillion",
        totalKi: "100 Septillion",
        affiliation: "Pride Troopers",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Vermoud.webp",
        characterTop: "-20px",
        characterLeft: "60px",
        characterClass: "w-[160px] h-[400px]"
    },
    {
        title: "Grand Priest",
        description: "Angel - Male",
        baseKi: "969 Googolplex",
        totalKi: "969 Googolplex",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Grand%20priest.webp",
        characterTop: "-20px",
        characterLeft: "30px",
        characterClass: "w-[230px] h-[400px]"
    },
    {
        title: "Kaio del nord (Kaito)",
        description: "Benign nucleic- Male",
        baseKi: "6.000",
        totalKi: "6.000",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Kaio_del_Norte.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Android 18",
        description: "Android - Female",
        baseKi: "280.000.000",
        totalKi: "300.000.000",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Androide_18_Artwork.webp",
        characterTop: "-30px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Gogeta",
        description: "Sayan - Male",
        baseKi: "250 Billion",
        totalKi: "15 septillion",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/transformaciones/gogeta.webp",
        characterTop: "-20px",
        characterLeft: "20px",
        characterClass: "w-[220px] h-[400px]"
    },
    {
        title: "Vegetto",
        description: "Sayan - Male",
        baseKi: "180 Billion",
        totalKi: "10.8 Septillion",
        affiliation: "Z Fighter",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/transformaciones/Vegetto.webp",
        characterTop: "-10px",
        characterLeft: "20px",
        characterClass: "w-[280px] h-[375px]"
    },
    {
        title: "Janemba",
        description: "Evil - Male",
        baseKi: "15 Billion",
        totalKi: "75 Billion",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/transformaciones/Janemba_artwork_SDBH.webp",
        characterTop: "-5px",
        characterLeft: "20px",
        characterClass: "w-[280px] h-[360px]"
    },
    {
        title: "Broly",
        description: "Sayan - Male",
        baseKi: "7 Quadrillion",
        totalKi: "11.2 Septillion",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/transformaciones/Broly_DBS_Base.webp",
        characterTop: "-20px",
        characterLeft: "50px",
        characterClass: "w-[150px] h-[400px]"
    },
    {
        title: "Kaio del Sud",
        description: "benign nucleic - Male",
        baseKi: "unknown",
        totalKi: "unknown",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Kaio_del_sur_cuerpo_completo.webp",
        characterTop: "-20px",
        characterLeft: "10px",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Kaio dell'Est",
        description: "Benign nucleic - Female",
        baseKi: "unknown",
        totalKi: "unknown",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/kaio%20del%20este.webp",
        characterTop: "-15px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[380px]"
    },
    {
        title: "Kaio dell'Ovest",
        description: "Benign nucleic - Male",
        baseKi: "unknown",
        totalKi: "unknown",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Kaio%20del%20oeste.webp",
        characterTop: "-10px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[370px]"
    },
    {
        title: "Gran Kaio",
        description: "Benign nucleic - Male",
        baseKi: "unknown",
        totalKi: "unknown",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Gran_kaio_sama12.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Kaio-shin dell'Est",
        description: "Nucleic - Male",
        baseKi: "unknown",
        totalKi: "unknown",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Kaio-shin_del_este_Artwork.webp",
        characterTop: "-20px",
        characterLeft: "20px",
        characterClass: "w-[230px] h-[400px]"
    },
    {
        title: "Kaio-shin del Nord",
        description: "Nucleic - Male",
        baseKi: "unknown",
        totalKi: "unknown",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Kaio-shin%20del%20norte.webp",
        characterTop: "-20px",
        characterLeft: "10px",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Kaio-shin del Sud",
        description: "Nucleic - Male",
        baseKi: "unknown",
        totalKi: "unknown",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Kaio-shin_del_Sur_Dokkan.webp",
        characterTop: "-25px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Kaio-shin dell' Ovest",
        description: "Benign nucleic - Female",
        baseKi: "unknown",
        totalKi: "unknown",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Kaio-shin_del_Oeste_Dokkan.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Gran Kaio-shin",
        description: "Benign nucleic - Male",
        baseKi: "unknown",
        totalKi: "unknown",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Gran_Kaio-shin_Artwork.webp",
        characterTop: "-20px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[400px]"
    },
    {
        title: "Kibito",
        description: "Nucleic - Male",
        baseKi: "unknown",
        totalKi: "unknown",
        affiliation: "Other",
        backgroundImage: "https://web.dragonball-api.com/images-compress/89980.webp",
        characterImage: "https://dragonball-api.com/characters/Kibito_Artwork.webp",
        characterTop: "-15px",
        characterLeft: "0",
        characterClass: "w-[280px] h-[380px]"
    },
];
</script>

<template>
    <!-- MAIN + DIV-IMG-CENTRALE + TITLE -->
    <main class="bg-[#272B33] flex flex-col justify-center items-center">
        <div
            class="w-full h-full flex flex-col justify-center items-center pt-[100px] lg:pt-[320px] lg:mb-[250px] sm:w-[480px] sm:h-[257.75px] md:w-[780px] md:h-[350px] md:mb-[250px] md:pt-[320px]">
            <img class="lg:w-[780px] lg:h-[350px] sm:w-[448px] sm:h-[201px] md:w-[780px] md:h-[350px]"
                src="https://web.dragonball-api.com/images-compress/logo_dragonballapi.webp" alt="img-centrale">
            <div class="flex justify-center items-center w-full">
                <h1 class="font-bold text-[24px] text-[#FBC02D] lg:text-[40px] md:text-[40px] font-[tahoma] ">The Dragon ball API</h1>
            </div>
        </div>
        <div id="container-card"
            class="gap-[100px] gap-y-[320px] py-10 mb-[320px] lg:gap-x-[70px] lg:grid-cols-3 xl:grid-cols-4 sm:grid-cols-1 md:grid-cols-2 grid place-items-center">
            <Cards v-for="(card, index) in cards" :key="index" v-bind="card" />
        </div>
    </main>
</template>

<style scoped>
</style>
