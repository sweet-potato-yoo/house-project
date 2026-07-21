<template>
    <div class="header">
        <div class="header-container">
            <div class="header-container-logo">
                <img src="@/shared/assets/images/logo.png" />
                <p class="header-container-text">Ink. House</p>
            </div>
            <Menu />
        </div>
    </div>
</template>
<script setup lang="ts">
import Menu from './Menu.vue';

</script>
<style lang="scss" scoped>
@use '@/shared/assets/ui/style.scss' as v; 
.header {
    width: 100%;
    background-color: v.$light-green;
    height: 100px;
    display: flex;
    justify-content: center;
    // position: sticky;
    // top: 0;
    // z-index: 300;
    &-container {
        max-width: 1100px;
        width: 100%;
        display: flex;
        flex-direction: row;
        align-items: center;
        justify-content: space-between;
        &-logo {
            display: flex;
            flex-direction: row;
            align-items: center;
            gap: 6px;
            img {
                width: 35px;
                height: 35px;
            }
        }
        &-text {
            font-size: 20px;
            font-weight: 700;
            color: v.$dark-green;
        }
    }
    p {
        cursor: pointer;
    }
}
</style>