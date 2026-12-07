<script setup>
import { onMounted, ref } from 'vue';

const joke = ref('');

onMounted(async () => {
    const response = await fetch('https://api.chucknorris.io/jokes/random');
    if (!response.ok) {
        throw new Error(`API request failed with status ${response.status}`);
    }
    const data = await response.json();
    joke.value = data.value;
});
</script>
<template>
    <h1>{{ joke }}</h1>
</template>