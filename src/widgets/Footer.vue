<template>
    <div class="footer">
        <div class="footer-container">
            <div class="footer-column star">
                <div class="footer-row" style="margin-bottom: 15px">
                    <img src="@/shared/assets/images/logo.png" class="footer-row-img" />
                    <p class="footer-row-title">Ink. House</p>
                </div>
                <div class="footer-column">
                    <p class="footer-column-title">+7 (999) 543-54-54</p>
                    <p class="footer-column-item">Мастерская</p>
                </div>
            </div>
            <div class="footer-items">
                <div class="footer-columns-div">
                    <div class="footer-column">
                        <p class="footer-column-title">Репродукции</p>
                        <p class="footer-column-item">Франция</p>
                        <p class="footer-column-item">Германия</p>
                        <p class="footer-column-item">Англия</p>
                    </div>
                    <div class="footer-column">
                        <p class="footer-column-title">Новинки</p>
                        <p class="footer-column-item">2021</p>
                        <p class="footer-column-item">2020</p>
                    </div>
                    <div class="footer-column">
                        <p class="footer-column-title">О нас</p>
                        <p class="footer-column-item">Художники</p>
                        <p class="footer-column-item">Менеджеры</p>
                    </div>
                </div>
                <div class="footer-column final">
                    <div class="footer-row">
                        <img src="@/shared/assets/images/facebook.svg" />
                        <img src="@/shared/assets/images/instagram.svg" />
                        <img src="@/shared/assets/images/youtube.svg" />
                    </div>
                    <p class="footer-column-item">Ink. House ®</p>
                    <p class="footer-column-item">All rights reserved</p>
                </div>
            </div>
        </div>
    </div>
</template>
<script setup lang="ts">

</script>
<style lang="scss" scoped>
@use '@/shared/assets/ui/style.scss' as v;
.footer {
    width: 100%;
    background-color: v.$light-green;
    color: v.$white;
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 170px;
    height: 100%;
    font-size: 18px;
    font-weight: 500;
    @media screen and (max-width: 750px) {
        padding: 10px;
        width: calc(100% - 20px);
    }
    &-container {
        display: flex;
        flex-direction: row;
        max-width: 1100px;
        width: 100%;
        justify-content: space-between;
        @media screen and (max-width: 750px) {
            flex-direction: column;
        }
    }
    &-column {
        display: flex;
        flex-direction: column;
        gap: 6px;
        &-title {
            color: v.$black;
            font-size: 20px;
        }
        &-item {
            color: v.$light-gray;
        }
    }
    &-row {
        display: flex;
        flex-direction: row;
        align-items: center;
        gap: 8px;
        &-img {
            width: 35px;
            height: 35px;
        }
        &-title {
            color: v.$dark-green;
            font-weight: 700;
            font-size: 20px;
        }
    }
    &-items {
        display: flex;
        flex-direction: row;
        width: 75%;
        justify-content: space-between;
        @media screen and (max-width: 750px) {
            width: 100%;
        }
    }
    &-columns-div {
        display: flex;
        flex-direction: row;
        max-width: 445px;
        width: 100%;
        justify-content: space-around;
        @media screen and (max-width: 750px) {
            justify-content: space-between;
        }
    }
}
.final {
    width: 130px;
    font-size: 12px;
    margin-left: 100px;
}
.star {
    @media screen and (max-width: 750px) {
        flex-direction: row;
        justify-content: space-between;
        margin-bottom: 30px;
    }
}
</style>