<template>
    <div class="hero">
        <div class="hero-container">
            <img src="@/shared/assets/images/bird.png" class="hero-container-img" />
            <div class="hero-container-content">
                <p class="hero-container-content-title">Реплики картин от <span class="hero-container-content-title-green">Ink. House</span></p>
                <p class="hero-container-content-text">Высокое качество отрисовки на плотной бумаге или льняном холсте. Редкие произведения, доступные цены.</p>
                <div class="hero-container-content-button">
                    <button class="main-button">Продукция</button>
                </div> 
            </div>
        </div>
    </div>
</template>
<script setup lang="ts">

</script>
<style lang="scss" scoped>
@use '@/shared/assets/ui/style.scss' as v; 
.hero {
    width: 100%;
    display: flex;
    justify-content: center;
    &-container {
        max-width: 1100px;
        width: 100%;
        display: flex;
        flex-direction: row;
        align-items: center;
        justify-content: center;
        gap: 30px;
        &-img {
            max-width: 540px;
            width: 100%;
            @media screen and (max-width: 750px) {
                max-width: 330px;
            }
        }
        @media screen and (max-width: 750px) {
            max-width: 690px;
            margin-bottom: 70px;
        }
    }
}
.hero-container-content {
    display: flex;
    flex-direction: column;
    max-width: 540px;
    width: 100%;
    justify-content: center;
    &-title {
        font-size: 60px;
        @media screen and (max-width: 750px) {
            font-size: 40px;
        }
    }
    &-title-green {
        color: v.$dark-green;
    }
    &-text {
        font-size: 18px;
        color: v.$light-gray;
        padding: 20px 0px 60px 0px;
    }
    &-button {
        max-width: 227px;
        @media screen and (max-width: 750px) {
            max-width: 210px;
        }
    }
}
</style>