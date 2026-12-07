<script setup>
import axios from 'axios';
import { onMounted, ref } from 'vue';
import ForecastDayCard from '../components/ForecastDayCard.vue';

const cities = {
  Tallinn: { latitude: 59.44, longitude: 24.75 },
  Tartu: { latitude: 58.38, longitude: 26.73 },
  'Pärnu': { latitude: 58.39, longitude: 24.50 },
  Narva: { latitude: 59.38, longitude: 28.19 },
};

const selectedCity = ref('Tallinn');
const days = ref([]);
const loading = ref(true);
const error = ref('');

async function loadForecast() {
  loading.value = true;
  error.value = '';

  try {
    const { data } = await axios.get('https://api.open-meteo.com/v1/forecast', {
      params: {
        ...cities[selectedCity.value],
        daily: 'temperature_2m_max,temperature_2m_min,precipitation_probability_max',
        timezone: 'Europe/Tallinn',
        forecast_days: 5,
      },
      timeout: 10000,
    });

    const forecast = data.daily;
    days.value = forecast.time.map((date, index) => ({
      date,
      high: forecast.temperature_2m_max[index],
      low: forecast.temperature_2m_min[index],
      precipitation: forecast.precipitation_probability_max[index],
    }));
  } catch {
    error.value = 'Ilmaprognoosi laadimine ebaõnnestus. Proovi uuesti.';
  } finally {
    loading.value = false;
  }
}

onMounted(loadForecast);
</script>

<template>
  <main class="section" lang="et">
    <div class="container">
      <header class="hero is-info mb-5">
        <div class="hero-body">
          <h1 class="title">Ilmaprognoos</h1>
          <p class="subtitle">Viie päeva prognoos</p>
        </div>
      </header>

      <div class="field mb-5">
        <label class="label" for="forecast-city">Vali linn</label>
        <div class="control">
          <div class="select">
            <select id="forecast-city" v-model="selectedCity" :disabled="loading" @change="loadForecast">
              <option v-for="(_, city) in cities" :key="city" :value="city">{{ city }}</option>
            </select>
          </div>
        </div>
      </div>


      <p v-if="loading" class="notification is-info is-light" role="status">
        Laadin ilmaprognoosi…
      </p>
      <div v-else-if="error" class="notification is-danger is-light">
        <p class="mb-3" role="alert">{{ error }}</p>
        <button class="button is-danger" type="button" @click="loadForecast">Proovi uuesti</button>
      </div>
      <div v-else class="columns is-multiline">
        <div v-for="day in days" :key="day.date" class="column is-one-third-tablet is-one-fifth-desktop">
          <ForecastDayCard :day="day" />
        </div>
      </div>

      <p class="is-size-7 mt-5">Andmed <a href="https://open-meteo.com/">Open-Meteolt</a></p>
    </div>
  </main>
</template>
