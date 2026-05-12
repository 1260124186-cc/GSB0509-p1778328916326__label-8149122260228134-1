<script setup lang="ts">
import { ref, onMounted } from 'vue';
import axios from 'axios';

interface WeatherHistory {
  city: string;
  timestamp: number;
}

const HISTORY_KEY = 'weather_search_history';
const MAX_HISTORY = 10;

const city = ref('北京');
const weatherData = ref<any>(null);
const loading = ref(false);
const error = ref('');
const displayedCity = ref('Beijing');
const historyList = ref<WeatherHistory[]>([]);

const emit = defineEmits(['weatherUpdate']);

const loadHistory = () => {
  try {
    const stored = localStorage.getItem(HISTORY_KEY);
    if (stored) {
      historyList.value = JSON.parse(stored);
    }
  } catch (e) {
    console.error('Failed to load history:', e);
    historyList.value = [];
  }
};

const saveHistory = (cityName: string) => {
  const now = Date.now();
  const filtered = historyList.value.filter(item => item.city !== cityName);
  filtered.unshift({ city: cityName, timestamp: now });
  if (filtered.length > MAX_HISTORY) {
    filtered.splice(MAX_HISTORY);
  }
  historyList.value = filtered;
  try {
    localStorage.setItem(HISTORY_KEY, JSON.stringify(filtered));
  } catch (e) {
    console.error('Failed to save history:', e);
  }
};

const formatTime = (timestamp: number) => {
  const date = new Date(timestamp);
  const month = date.getMonth() + 1;
  const day = date.getDate();
  const hours = date.getHours().toString().padStart(2, '0');
  const minutes = date.getMinutes().toString().padStart(2, '0');
  return `${month}/${day} ${hours}:${minutes}`;
};

const searchFromHistory = (cityName: string) => {
  city.value = cityName;
  fetchWeather();
};

const fetchWeather = async () => {
  if (!city.value) return;
  loading.value = true;
  error.value = '';
  try {
    const res = await axios.get(`/api/weather/${encodeURIComponent(city.value)}?format=j1`);
    console.log('res:', res);

    if (res.data && res.data.current_condition && res.data.current_condition.length > 0) {
      const current = res.data.current_condition[0];
      const forecasts = res.data.weather || [];

      weatherData.value = {
        wendu: current.temp_C,
        ganmao: current.weatherDesc[0].value,
        forecast: forecasts.map((day: any) => ({
          date: day.date,
          type: day.hourly && day.hourly.length > 0 ? day.hourly[4].weatherDesc[0].value : '',
          low: day.mintempC + '°C',
          high: day.maxtempC + '°C',
          fengxiang: ''
        }))
      };

      displayedCity.value = city.value;
      saveHistory(city.value);
      emit('weatherUpdate', current.weatherDesc[0].value);
    } else {
      error.value = 'City not found or API unavailable.';
    }
  } catch (e) {
    console.error(e);
    error.value = 'Network error fetching weather.';
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  loadHistory();
  fetchWeather();
});
</script>

<template>
  <div class="weather-container glass">
    <div class="search-box">
      <input v-model="city" @keyup.enter="fetchWeather" placeholder="Enter city name (e.g. Beijing)..." />
      <button @click="fetchWeather" :disabled="loading" class="search-btn">
        <span v-if="loading" class="spinner"></span>
        <span v-else>Search</span>
      </button>
    </div>

    <div v-if="historyList.length > 0" class="history-section">
      <div class="history-title">Recent Searches</div>
      <div class="history-list">
        <div
          v-for="(item, index) in historyList"
          :key="index"
          class="history-item"
          @click="searchFromHistory(item.city)"
        >
          <span class="history-city">{{ item.city }}</span>
          <span class="history-time">{{ formatTime(item.timestamp) }}</span>
        </div>
      </div>
    </div>

    <div v-if="error" class="error">{{ error }}</div>

    <div v-if="weatherData" class="weather-info">
      <h2>{{ displayedCity }}</h2>

      <!-- Hover to switch image feature -->
      <div class="weather-icon-wrapper">
        <div class="weather-icon default-icon">
          <!-- Simple CSS Sun/Cloud representation or Emoji -->
          <span>🌤️</span>
        </div>
        <div class="weather-icon hover-icon">
          <!-- Text or alternate icon on hover -->
          <span>👀</span>
        </div>
      </div>

      <div class="current-weather">
        <span class="temp">{{ weatherData.wendu }}°C</span>
        <span class="desc">{{ weatherData.ganmao }}</span>
      </div>

      <div class="forecast">
        <div v-for="(day, index) in weatherData.forecast" :key="index" class="day-card">
          <div class="date">{{ day.date }}</div>
          <div class="type">{{ day.type }}</div>
          <div class="temps">{{ day.low }} - {{ day.high }}</div>
        </div>
      </div>
    </div>
  </div>
</template>


<style scoped>
.weather-container {
  padding: 2.5rem;
  width: 100%;
  max-width: 700px;
  margin-bottom: 2rem;
  color: inherit;
  transition: all 0.3s;
}

.search-box {
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
}

.history-section {
  margin-bottom: 20px;
}

.history-title {
  font-size: 0.85rem;
  font-weight: 600;
  opacity: 0.7;
  margin-bottom: 8px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.history-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.history-item {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 6px 12px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.25s;
  backdrop-filter: blur(4px);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

.history-item:hover {
  background: rgba(255, 255, 255, 0.5);
  transform: translateY(-1px);
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
}

.history-city {
  font-weight: 500;
  font-size: 0.9rem;
}

.history-time {
  font-size: 0.75rem;
  opacity: 0.6;
}

input {
  flex: 1;
  padding: 14px 16px;
  border-radius: 10px;
  border: 1px solid rgba(0,0,0,0.1);
  outline: none;
  font-size: 1.05rem;
  background: rgba(255,255,255,0.8);
  transition: all 0.3s;
  font-family: inherit;
}

input:focus {
  background: #fff;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 4px rgba(62, 175, 124, 0.2);
}

button {
  padding: 12px 28px;
  border-radius: 10px;
  border: none;
  background: var(--primary-color);
  color: white;
  cursor: pointer;
  transition: all 0.25s;
  font-weight: 600;
  font-size: 1.05rem;
  letter-spacing: 0.5px;
  box-shadow: 0 2px 6px rgba(62, 175, 124, 0.3);
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 12px rgba(62, 175, 124, 0.4);
  filter: brightness(1.05);
}

button:active {
  transform: translateY(0);
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
}

.spinner {
  display: inline-block;
  width: 20px;
  height: 20px;
  border: 3px solid rgba(255,255,255,0.3);
  border-radius: 50%;
  border-top-color: #fff;
  animation: spin 0.8s ease-in-out infinite;
  vertical-align: middle;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.error {
  color: #ff4d4f;
  margin-bottom: 15px;
  font-weight: 600;
  background: rgba(255, 77, 79, 0.1);
  padding: 10px;
  border-radius: 8px;
}

.weather-info {
  text-align: center;
}

/* Hover Image Switch Styles */
.weather-icon-wrapper {
  position: relative;
  height: 90px;
  width: 90px;
  margin: 10px auto 15px;
  cursor: pointer;
  transition: transform 0.3s;
}

.weather-icon-wrapper:hover {
  transform: scale(1.1) rotate(5deg);
}

.weather-icon {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  font-size: 5rem;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: opacity 0.3s ease, transform 0.3s ease;
  filter: drop-shadow(0 2px 4px rgba(0,0,0,0.1));
}

.hover-icon {
  opacity: 0;
}

.weather-icon-wrapper:hover .default-icon {
  opacity: 0;
}

.weather-icon-wrapper:hover .hover-icon {
  opacity: 1;
}

.current-weather {
  margin: 10px 0 20px;
}

.temp {
  font-size: 4rem;
  font-weight: 800;
  display: block;
}

.desc {
  margin-bottom: 20px;
  display: block;
  font-size: 0.9rem;
  opacity: 0.9;
  line-height: 1.4;
}

.forecast {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  gap: 10px;
  margin-top: 20px;
}

.day-card {
  background: rgba(255,255,255,0.25);
  padding: 10px;
  border-radius: 8px;
  font-size: 0.9rem;
  display: flex;
  flex-direction: column;
  gap: 4px;
  transition: all 0.25s;
  box-shadow: 0 2px 6px rgba(255, 255, 255, .3);
}
.day-card:hover {
  background: rgba(255,255,255,0.5);
  transform: translateY(-2px);
}
</style>
