<template>
    <div class="pictures">
        <PictureItem v-for="picture in pictures" :key="picture.id" :picture="picture" />
    </div>
</template>
<script setup lang="ts">
import PictureItem from './PictureItem.vue';

const props = defineProps(['pictures']);
</script>
<style lang="scss" scoped>
@use '@/shared/assets/ui/style.scss' as v;
.pictures {
    display: grid;
    grid-template-columns: repeat(3, 350px);
    gap: 30px;
    justify-content: center;
    @media screen and (max-width: 750px) {
        grid-template-columns: repeat(2, 330px);
    }
}
</style>