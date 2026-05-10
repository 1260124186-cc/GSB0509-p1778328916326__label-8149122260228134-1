<script setup lang="ts">
import { ref } from 'vue';
import WeatherCard from './components/WeatherCard.vue';
import MessageBoard from './components/MessageBoard.vue';

const bgStyle = ref({
  backgroundImage: 'linear-gradient(135deg, #a8edea 0%, #fed6e3 100%)'
});

const isDark = ref(false);

const skins = [
  { name: 'Default', bg: 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)' },
  { name: 'Sunny', bg: 'linear-gradient(120deg, #f6d365 0%, #fda085 100%)' },
  { name: 'Rainy', bg: 'linear-gradient(to top, #cfd9df 0%, #e2ebf0 100%)' },
  { name: 'Cloudy', bg: 'linear-gradient(to top, #dfe9f3 0%, white 100%)' },
  { name: 'Snow', bg: 'linear-gradient(to top, #e6e9f0 0%, #eef1f5 100%)' }
];

let currentSkinIndex = 0;

const updateBackground = (weatherType: string) => {
  const type = weatherType.toLowerCase();
  let skinName = 'Default';

  if (type.includes('rain') || type.includes('drizzle') || type.includes('storm')) {
    skinName = 'Rainy';
  } else if (type.includes('sunny') || type.includes('clear')) {
    skinName = 'Sunny';
  } else if (type.includes('cloud') || type.includes('overcast') || type.includes('mist')) {
    skinName = 'Cloudy';
  } else if (type.includes('snow') || type.includes('ice')) {
    skinName = 'Snow';
  }

  const skin = skins.find(s => s.name === skinName) || skins[0];
  bgStyle.value = { backgroundImage: skin.bg };
  // Sync index for manual toggle
  currentSkinIndex = skins.findIndex(s => s.name === skinName);
};

const nextSkin = () => {
  currentSkinIndex = (currentSkinIndex + 1) % skins.length;
  bgStyle.value = { backgroundImage: skins[currentSkinIndex].bg };
};

const toggleTheme = () => {
  isDark.value = !isDark.value;
  if (isDark.value) {
    document.body.classList.add('dark-mode');
  } else {
    document.body.classList.remove('dark-mode');
  }
};
</script>

<template>
  <div class="app-container" :style="bgStyle">
    <!-- Dark Mode Overlay -->
    <div class="bg-overlay" :class="{ active: isDark }"></div>

    <header>
      <h1>Weather & Talk</h1>
      <div class="controls">
        <button class="theme-btn" @click="nextSkin" title="Switch Background">
          🎨 Skin
        </button>
        <button class="theme-btn" @click="toggleTheme">
          {{ isDark ? '☀️ Light' : '🌙 Dark' }}
        </button>
      </div>
    </header>

    <main>
      <WeatherCard @weatherUpdate="updateBackground" />
      <MessageBoard />
    </main>
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  width: 100%;
  position: absolute;
  top: 0;
  left: 0;
  display: flex;
  flex-direction: column;
  transition: background 1s ease;
  background-size: cover;
  background-position: center;
  /* Make sure children sit above overlay */
  z-index: 0;
}

.bg-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.5s ease;
  z-index: 1;
}

.bg-overlay.active {
  opacity: 1;
}

header, main {
  position: relative;
  z-index: 2; /* Ensure content is above overlay */
}

header {
  padding: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 800px;
  margin: 0 auto;
  width: 100%;
  box-sizing: border-box;
}

h1 {
  margin: 0;
  color: #fff;
  text-shadow: 0 2px 4px rgba(0,0,0,0.2);
}

main {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 20px;
}

.controls {
  display: flex;
  gap: 10px;
}

.theme-btn {
  background: rgba(255,255,255,0.25);
  border: 1px solid rgba(255,255,255,0.4);
  padding: 8px 16px;
  border-radius: 20px;
  cursor: pointer;
  color: white;
  font-weight: 600;
  backdrop-filter: blur(4px);
  transition: all 0.3s;
  text-shadow: 0 1px 2px rgba(0,0,0,0.1);
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.theme-btn:hover {
  background: rgba(255,255,255,0.4);
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0,0,0,0.2);
}

.theme-btn:active {
  transform: translateY(0);
}
</style>
