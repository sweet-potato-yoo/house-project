<template>
    <div class="promo">
        <div class="promo-content">
            <div class="promo-content-header">
                <img src="/images/star.png" class="promo-content-header-img" />
                <p class="promo-content-header-title">Новая коллекция французских авторов</p>
            </div>
            <div class="promo-content-text">
                <p>Сложно сказать, почему акционеры крупнейших компаний призывают нас к новым свершениям, которые, в свою очередь, должны быть заблокированы в рамках своих собственных рациональных ограничений. </p>
                <p>Принимая во внимание показатели успешности, граница обучения кадров предопределяет высокую востребованность направлений прогрессивного развития.</p>
            </div>
            <button class="promo-content-button main-button">Ознакомиться</button>
        </div>
    </div>
</template>
<script setup lang="ts">

</script>
<style lang="scss" scoped>
@use '@/shared/assets/ui/style.scss' as v;
.promo {
    display: flex;
    flex-direction: column;
    background: linear-gradient(to right, rgba(0, 0, 0, 0.8), rgba(0, 0, 0, 0)), 
        url('/public/images/promo.png') no-repeat center center / cover;
    align-items: center;
    max-height: 570px;
    width: 100%;
    padding: 70px 0px;
    &-content {
        max-width: 1110px;
        width: 100%;
        display: flex;
        flex-direction: column;
        color: v.$white;
        &-text {
            display: flex;
            flex-direction: column;
            max-width: 540px;
            font-size: 18px;
            font-weight: 500;
            margin-top: 20px;
            margin-bottom: 60px;
            gap: 20px;
            @media screen and (max-width: 750px) {
                margin-top: 30px;
                margin-bottom: 30px;
                background-size: 100% 100%;
            }
        }
    }
}
.promo-content-header {
    display: flex;
    flex-direction: row;
    align-items: center;
    @media screen and (max-width: 750px) {
        gap: 20px;
    }
    &-title {
        font-size: 40px;
        font-weight: 500;
        max-width: 420px;
        @media screen and (max-width: 750px) {
            font-size: 30px;
        }
    }
    &-img {
        width: 80px;
        height: 80px;
    }
}
.promo-content-button {
    background-color: v.$yellow;
    color: #000;
    border: 1px solid v.$yellow;
    &:hover {
        background-color: v.$yellow-hover;
        color: v.$black;
        border: 1px solid v.$yellow-hover;
    }
    &:active {
        background-color: v.$yellow-active;
        color: v.$black;
        border: 1px solid v.$yellow-active;
    }
}
</style>