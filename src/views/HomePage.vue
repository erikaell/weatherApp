<script setup lang="ts">

import {
  IonPage,
  IonContent
} from '@ionic/vue'

import {
  ref,
  onMounted,
  computed
} from 'vue'

interface WeatherItem {
  day: string
  time: string
  temp: number
}

const weatherData =
  ref<WeatherItem[]>([])

const currentTemp =
  ref<number>(0)

/* FORMAT HOUR */

const formatHour = (
  dateString: string
): string => {

  return new Date(dateString)
    .toLocaleTimeString(
      'id-ID',
      {
        hour: '2-digit',
        minute: '2-digit'
      }
    )
}

/* FORMAT DAY */

const formatDay = (
  dateString: string
): string => {

  return new Date(dateString)
    .toLocaleDateString(
      'id-ID',
      {
        weekday: 'long',
        day: 'numeric',
        month: 'long'
      }
    )
}

/* STATUS */

const weatherStatus =
  computed(() => {

    if (currentTemp.value >= 32) {
      return 'Panas'
    }

    if (currentTemp.value >= 28) {
      return 'Cerah'
    }

    if (currentTemp.value >= 24) {
      return 'Berawan'
    }

    return 'Hujan'
})

/* ICON */

const getIcon = (
  temp: number
): string => {

  if (temp >= 32) {
    return '☀️'
  }

  if (temp >= 28) {
    return '🌤️'
  }

  if (temp >= 24) {
    return '☁️'
  }

  return '🌧️'
}

/* FETCH WEATHER */

const getWeather =
  async (): Promise<void> => {

  try {

    const response =
      await fetch(
        'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
      )

    const data =
      await response.json()

    const times: string[] =
      data.hourly.time

    const temperatures: number[] =
      data.hourly.temperature_2m

    currentTemp.value =
      temperatures[0]

    weatherData.value =
      times.map(
        (
          time: string,
          index: number
        ) => ({

          day:
            formatDay(time),

          time:
            formatHour(time),

          temp:
            temperatures[index]

        })
      )

  } catch (error) {

    console.error(error)
  }
}

onMounted(() => {

  getWeather()
})

</script>

<template>

<IonPage>

<IonContent fullscreen>

<div class="app">

  <!-- OVERLAY -->

  <div class="overlay"></div>

  <!-- HEADER -->

  <div class="header">

    <p class="location">
      Jakarta
    </p>

  </div>

  <!-- MAIN WEATHER -->

  <div class="main-section">

    <div class="main-icon">
      {{ getIcon(currentTemp) }}
    </div>

    <h1 class="main-temp">
      {{ currentTemp }}°
    </h1>

    <p class="status">
      {{ weatherStatus }}
    </p>

  </div>

  <!-- FORECAST CARD -->

  <div class="forecast-card">

    <div class="card-title">
      Perkiraan Cuaca per Jam
    </div>

    <div
      class="forecast-item"

      v-for="
        (item, index)
        in weatherData
      "

      :key="index"
    >

      <!-- LEFT -->

      <div class="forecast-left">

        <p class="forecast-day">
          {{ item.day }}
        </p>

        <p class="forecast-hour">
          {{ item.time }}
        </p>

      </div>

      <!-- CENTER -->

      <div class="forecast-icon">
        {{ getIcon(item.temp) }}
      </div>

      <!-- RIGHT -->

      <p class="forecast-temp">
        {{ item.temp }}°
      </p>

    </div>

  </div>

</div>

</IonContent>

</IonPage>

</template>

<style scoped>

@import url(
'https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700&display=swap'
);

.app {

  min-height: 100vh;

  padding: 22px;

background:
  radial-gradient(
    circle at top,
    rgba(120, 170, 255, 0.35),
    transparent 35%
  ),

  radial-gradient(
    circle at bottom,
    rgba(100, 120, 255, 0.25),
    transparent 40%
  ),

  linear-gradient(
    180deg,
    #0f1729 0%,
    #182544 35%,
    #22345f 65%,
    #2b4c7e 100%
  );

  color: white;

  font-family:
    'Roboto',
    sans-serif;

  position: relative;

  overflow: hidden;
}

/* OVERLAY */

.overlay {

  position: absolute;

  inset: 0;

  background:
    radial-gradient(
      circle at top,
      rgba(255,255,255,0.12),
      transparent 60%
    );

  pointer-events: none;
}

/* HEADER */

.header {

  display: flex;

  justify-content: center;

  align-items: center;

  margin-top: 20px;
}

.location {

  font-size: 24px;

  font-weight: 500;

  letter-spacing: 0.5px;

  color:
    rgba(255,255,255,0.95);
}

/* MAIN SECTION */

.main-section {

  text-align: center;

  margin-top: 40px;

  margin-bottom: 40px;
}

.main-icon {

  font-size: 58px;

  margin-bottom: 10px;
}

.main-temp {

  font-size: 120px;

  font-weight: 300;

  margin: 0;

  line-height: 1;
}

.status {

  font-size: 28px;

  font-weight: 500;

  margin-top: 10px;

  color:
    rgba(255,255,255,0.92);
}

/* FORECAST CARD */

.forecast-card {

  background:
    rgba(255,255,255,0.08);

  backdrop-filter:
    blur(14px);

  border-radius: 28px;

  padding: 20px;

  margin-bottom: 20px;
}

/* CARD TITLE */

.card-title {

  font-size: 18px;

  font-weight: 600;

  margin-bottom: 18px;

  color:
    rgba(255,255,255,0.92);
}

/* FORECAST ITEM */

.forecast-item {

  display: flex;

  align-items: center;

  justify-content: space-between;

  padding: 18px 0;

  border-bottom:
    1px solid
    rgba(255,255,255,0.08);
}

.forecast-item:last-child {

  border-bottom: none;
}

/* LEFT */

.forecast-left {

  display: flex;

  flex-direction: column;

  width: 45%;
}

.forecast-day {

  font-size: 16px;

  font-weight: 500;

  margin: 0;
}

.forecast-hour {

  margin-top: 6px;

  font-size: 14px;

  opacity: 0.7;
}

/* CENTER */

.forecast-icon {

  font-size: 30px;
}

/* RIGHT */

.forecast-temp {

  font-size: 24px;

  font-weight: 600;

  min-width: 60px;

  text-align: right;
}

</style>