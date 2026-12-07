<script setup>
defineProps({
  day: {
    type: Object,
    required: true,
  },
});

const dateFormat = new Intl.DateTimeFormat('et-EE', {
  weekday: 'long',
  day: 'numeric',
  month: 'long',
  timeZone: 'UTC',
});

const numberFormat = new Intl.NumberFormat('et-EE', {
  maximumFractionDigits: 1,
});

function formatReading(value, unit) {
  return Number.isFinite(value) ? `${numberFormat.format(value)} ${unit}` : '—';
}
</script>

<template>
  <article class="card">
    <div class="card-content">
      <h2 class="title is-5 mb-4">
        <time :datetime="day.date">{{ dateFormat.format(new Date(day.date)) }}</time>
      </h2>
      <dl>
        <div class="mb-3">
          <dt class="is-size-7">Kõrgeim</dt>
          <dd class="is-size-4 has-text-weight-semibold">{{ formatReading(day.high, '°C') }}</dd>
        </div>
        <div class="mb-3">
          <dt class="is-size-7">Madalaim</dt>
          <dd class="has-text-weight-medium">{{ formatReading(day.low, '°C') }}</dd>
        </div>
        <div>
          <dt class="is-size-7">Sademete tõenäosus</dt>
          <dd class="has-text-weight-medium">{{ formatReading(day.precipitation, '%') }}</dd>
        </div>
      </dl>
    </div>
  </article>
</template>
