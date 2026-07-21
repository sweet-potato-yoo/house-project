<template>
    <div class="catalog">
        <div class="catalog-main">
            <div class="catalog-main-head">
                <p class="catalog-main-head-title">Репродукции</p>
                <div class="catalog-main-head-coutries">
                    <button v-for="country in countries" :key="country.id" :class="selectedCountry === country.name ? 'country-button selected' : 'country-button'" @click="onCoutryClick(country.id)">{{ country.name }}</button>
                </div>
            </div>
            <Pictures :pictures="countryPictures" />
        </div>
    </div>
</template>
<script setup lang="ts">
import { ref, computed } from 'vue'
import Pictures from './Pictures.vue';
import { pictures, countries } from '@/shared/api/index.ts';
const selectedCountry = ref(countries[0]?.name);

const countryPictures = computed(() => {
    return pictures.filter(item => item.country === selectedCountry.value)[0]?.pictures;
})

const onCoutryClick = (id: number) => {
    selectedCountry.value = countries.filter(item => item.id === id)[0]?.name
}
</script>
<style lang="scss" scoped>
@use '@/shared/assets/ui/style.scss' as v;
.catalog {
    width: 100%;
    display: flex;
    justify-content: center;
    &-main {
        display: flex;
        flex-direction: column;
        gap: 30px;
        padding-bottom: 70px;
        &-head {
            display: flex;
            flex-direction: row;
            align-items: center;
            justify-content: space-between;
            &-coutries {
                display: flex;
                flex-direction: row;
                gap: 30px;
            }
            &-title {
                font-size: 40px;
                font-weight: 500;
                @media screen and (max-width: 750px) {
                    font-size: 30px;
                }
            }
        }
    }
}
.country-button {
    border-radius: 20px;
    padding: 10px 20px 10px 20px;
    background-color: v.$light-green;
    height: 43px;
    color: v.$black;
    border: 1px solid v.$light-green;
    font-size: 20px;
    font-weight: 500;
    transition: all 0.2s ease-in-out;
    &:hover {
        border: 1px solid v.$dark-green;
        background-color: v.$dark-green;
        color: v.$white;
    }
    &:active {
        border: 1px solid v.$green-focus;
        background-color: v.$green-focus;
        color: v.$white;
    }
}
.selected {
    background-color: v.$dark-green;
    color: v.$white;
}
</style>