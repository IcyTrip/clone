<script setup>
    import { cardData } from '@/models/cardData';
</script>

<template>
    <div class="container">
        <div class="row">
            <div class="col-4" v-for="card in cardData" :key="card.id">
                <div class="card">
                    <img :src="card.img" class="card-img-top" alt="Card image">
                </div>
            </div>
        </div>
    </div>
</template>

<style lang="scss">

</style>