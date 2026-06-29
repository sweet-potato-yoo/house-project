<template>
    <div class="picture">
        <img :src="picture.image" class="picture-image" />
        <p class="picture-author">{{ picture.author }}</p>
        <p class="picture-title">{{ picture.title }}</p>
        <p class="picture-material">{{ picture.material }}</p>
        <p class="picture-price">{{ picture.price }}</p>
        <button class="main-button">В корзину</button>
    </div>
</template>
<script setup lang="ts">
const props = defineProps(['picture'])
</script>
<style lang="scss" scoped>
@use '@/shared/assets/ui/style.scss' as v;
.picture {
    max-width: 350px;
    width: calc(100% - 40px);
    background-color: v.$light-green;
    display: flex;
    flex-direction: column;
    padding: 20px;
    font-size: 18px;
    color: v.$black;
    &-author {
        color: v.$light-gray;
        margin: 20px 0px 10px 0px;
    }
    &-title {
        font-size: 30px;
        font-weight: 500;
        margin-bottom: 8px;
    }
    &-material {
        margin-bottom: 30px;
    }
    &-price {
        font-size: 24px;
        color: v.$dark-green;
        margin-bottom: 20px;
    }
}
</style>