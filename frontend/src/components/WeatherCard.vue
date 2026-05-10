<script setup lang="ts">
import { ref, onMounted } from 'vue';
import axios from 'axios';

interface HistoryItem {
  city: string;
  timestamp: number;
}

const HISTORY_KEY = 'weather_search_history';
const MAX_HISTORY = 10;

const city = ref('北京');
const weatherData = ref<any>(null);
const loading = ref(false);
const error = ref('');
const history = ref<HistoryItem[]>([]);
const showHistory = ref(false);

const displayedCity = ref('Beijing');

const emit = defineEmits(['weatherUpdate']);

const loadHistory = () => {
  try {
    const saved = localStorage.getItem(HISTORY_KEY);
    if (saved) {
      history.value = JSON.parse(saved);
    }
  } catch (e) {
    console.error('Failed to load history:', e);
  }
};

const saveHistory = () => {
  try {
    localStorage.setItem(HISTORY_KEY, JSON.stringify(history.value));
  } catch (e) {
    console.error('Failed to save history:', e);
  }
};

const addToHistory = (cityName: string) => {
  const filtered = history.value.filter(item => item.city !== cityName);
  filtered.unshift({ city: cityName, timestamp: Date.now() });
  if (filtered.length > MAX_HISTORY) {
    filtered.pop();
  }
  history.value = filtered;
  saveHistory();
};

const formatTime = (timestamp: number) => {
  const date = new Date(timestamp);
  const now = new Date();
  const diff = now.getTime() - date.getTime();
  const minutes = Math.floor(diff / 60000);
  const hours = Math.floor(diff / 3600000);
  const days = Math.floor(diff / 86400000);

  if (minutes < 1) return '刚刚';
  if (minutes < 60) return `${minutes}分钟前`;
  if (hours < 24) return `${hours}小时前`;
  if (days < 7) return `${days}天前`;

  return `${date.getMonth() + 1}/${date.getDate()} ${String(date.getHours()).padStart(2, '0')}:${String(date.getMinutes()).padStart(2, '0')}`;
};

const searchFromHistory = (cityName: string) => {
  city.value = cityName;
  showHistory.value = false;
  fetchWeather();
};

const clearHistory = () => {
  history.value = [];
  saveHistory();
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
      addToHistory(city.value);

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
});

fetchWeather();
</script>

<template>
  <div class="weather-container glass">
    <div class="search-box">
      <input
        v-model="city"
        @keyup.enter="fetchWeather"
        @focus="showHistory = true"
        placeholder="Enter city name (e.g. Beijing)..."
      />
      <button @click="fetchWeather" :disabled="loading" class="search-btn">
        <span v-if="loading" class="spinner"></span>
        <span v-else>Search</span>
      </button>
    </div>

    <div v-if="showHistory && history.length > 0" class="history-panel" @click.stop>
      <div class="history-header">
        <span class="history-title">搜索历史</span>
        <button class="clear-history-btn" @click="clearHistory">清空</button>
      </div>
      <div class="history-list">
        <div
          v-for="item in history"
          :key="item.timestamp"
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

      <div class="weather-icon-wrapper">
        <div class="weather-icon default-icon">
          <span>🌤️</span>
        </div>
        <div class="weather-icon hover-icon">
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
  margin-bottom: 30px;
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

.history-panel {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 10px;
  margin-bottom: 20px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
}

.history-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  border-bottom: 1px solid rgba(0, 0, 0, 0.05);
}

.history-title {
  font-weight: 600;
  font-size: 0.9rem;
  color: #333;
}

.clear-history-btn {
  padding: 6px 14px;
  font-size: 0.85rem;
  background: transparent;
  color: #999;
  border: 1px solid #ddd;
  box-shadow: none;
  transition: all 0.2s;
}

.clear-history-btn:hover {
  color: #ff4d4f;
  border-color: #ff4d4f;
  background: transparent;
  transform: none;
  box-shadow: none;
  filter: none;
}

.history-list {
  max-height: 300px;
  overflow-y: auto;
}

.history-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 16px;
  cursor: pointer;
  transition: background 0.2s;
  border-bottom: 1px solid rgba(0, 0, 0, 0.03);
}

.history-item:last-child {
  border-bottom: none;
}

.history-item:hover {
  background: rgba(62, 175, 124, 0.08);
}

.history-city {
  font-weight: 500;
  color: #333;
}

.history-time {
  font-size: 0.85rem;
  color: #999;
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
