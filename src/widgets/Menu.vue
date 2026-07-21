<template>
    <div class="main-menu">
        <p class="main-menu-item">Репродукции</p>
        <p class="main-menu-item">Новинки</p>
        <p class="main-menu-item">О нас</p>
        <img src="@/shared/assets/images/cart.svg" />
    </div>
</template>
<script setup lang="ts">
</script>
<style lang="scss" scoped>
@use '@/shared/assets/ui/style.scss' as v; 
.main-menu {
    display: flex;
    flex-direction: row;
    gap: 60px;
    align-items: center;
    &-item {
        font-weight: 500;
    }
    p {
        cursor: pointer;
        &:hover {
            color: v.$dark-green;
        }
        &:active {
            color: v.$green-focus;
        }
    }
}
</style>