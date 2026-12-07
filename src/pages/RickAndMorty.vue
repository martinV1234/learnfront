<script setup>
import axios from 'axios';
import { onMounted, ref } from 'vue';
import CharacterCard from '../components/CharacterCard.vue';

const firstPage = 'https://rickandmortyapi.com/api/character';
const characters = ref([]);
const info = ref({ next: null, prev: null });
const loading = ref(true);
const failedUrl = ref(null);

async function getCharacters(url) {
    loading.value = true;
    failedUrl.value = null;

    try {
        const { data } = await axios.get(url, { timeout: 10000 });
        characters.value = data.results;
        info.value = data.info;
    } catch {
        failedUrl.value = url;
    } finally {
        loading.value = false;
    }
}

onMounted(() => getCharacters(firstPage));
</script>

<template>
    <div class="is-flex is-justify-content-space-between mb-4">
        <button class="button is-primary" type="button" :disabled="loading || !info.prev"
            @click="getCharacters(info.prev)">Prev</button>
        <button class="button is-primary" type="button" :disabled="loading || !info.next"
            @click="getCharacters(info.next)">Next</button>
    </div>

    <p v-if="loading" class="notification is-info is-light" role="status">Loading characters…</p>
    <div v-else-if="failedUrl" class="notification is-danger is-light">
        <p class="mb-3" role="alert">Could not load characters.</p>
        <button class="button is-danger" type="button" @click="getCharacters(failedUrl)">Try again</button>
    </div>

    <div class="columns is-multiline">
        <div v-for="character in characters" :key="character.id" class="column is-half-tablet is-one-quarter-desktop">
            <CharacterCard :character="character" />
        </div>
    </div>
</template>
