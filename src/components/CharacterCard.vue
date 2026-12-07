<script setup>
defineProps({
    character: {
        type: Object,
        required: true
    }
});
</script>

<template>
    <div class="column is-one-quarter">
        <div class="card">
            <div class="card-image">
                <figure class="image is-square">
                    <img :src="character.image" :alt="character.name">
                </figure>
            </div>
            <div class="card-content">
                <p class="title is-5">{{ character.name }}</p>
                <p>{{ character.status }} - {{ character.species }}</p>
            </div>
        </div>
    </div>
</template>
