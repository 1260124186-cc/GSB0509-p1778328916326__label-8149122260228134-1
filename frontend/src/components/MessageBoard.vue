<script setup lang="ts">
import { ref, onMounted } from 'vue';

interface Message {
  id: number;
  nickname: string;
  content: string;
  timestamp: string;
}

const messages = ref<Message[]>([]);
const nickname = ref('');
const content = ref('');

const STORAGE_KEY = 'weather_app_messages';

const loadMessages = () => {
  const stored = localStorage.getItem(STORAGE_KEY);
  if (stored) {
    try {
      messages.value = JSON.parse(stored);
    } catch (e) {
      console.error('Failed to parse messages', e);
    }
  }
};

const saveMessages = () => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(messages.value));
};

const postMessage = () => {
  if (!nickname.value || !content.value) return;
  
  const newMessage: Message = {
    id: Date.now(),
    nickname: nickname.value,
    content: content.value,
    timestamp: new Date().toISOString()
  };
  
  // Add to beginning
  messages.value.unshift(newMessage);
  saveMessages();
  
  // Clear input
  content.value = '';
};

const deleteMessage = (id: number) => {
  messages.value = messages.value.filter(m => m.id !== id);
  saveMessages();
};

onMounted(() => {
  loadMessages();
});
</script>

<template>
  <div class="message-board glass">
    <h3>Community Message Board (Local)</h3>
    
    <div class="post-form">
      <input v-model="nickname" placeholder="Your Nickname" class="input-nick" />
      <textarea v-model="content" placeholder="Leave a message..." rows="2"></textarea>
      <button @click="postMessage" :disabled="!nickname || !content">
        Post Message
      </button>
    </div>

    <div class="divider"></div>

    <div class="message-list">
      <div v-if="messages.length === 0" class="empty">No messages yet. Messages are saved in your browser.</div>
      <div v-for="msg in messages" :key="msg.id" class="message-item">
        <div class="msg-header">
          <strong>{{ msg.nickname }}</strong>
          <span class="actions">
            <span class="time">{{ new Date(msg.timestamp).toLocaleString() }}</span>
            <button class="delete-btn" @click="deleteMessage(msg.id)">×</button>
          </span>
        </div>
        <div class="msg-content">{{ msg.content }}</div>
      </div>
    </div>
  </div>
</template>


<style scoped>
.message-board {
  width: 100%;
  max-width: 700px;
  padding: 30px;
  margin-top: 30px;
  transition: all 0.3s ease;
}

h3 {
  margin-top: 0;
  text-align: center;
  font-weight: 600;
  letter-spacing: 0.5px;
  margin-bottom: 25px;
  opacity: 0.9;
}

.divider {
  height: 1px;
  background: rgba(0,0,0,0.08);
  margin: 30px 0;
}

.message-list {
  max-height: 500px;
  overflow-y: auto;
  padding-right: 5px; /* Space for scrollbar */
}

/* Custom Scrollbar */
.message-list::-webkit-scrollbar {
  width: 6px;
}
.message-list::-webkit-scrollbar-track {
  background: transparent;
}
.message-list::-webkit-scrollbar-thumb {
  background: rgba(0,0,0,0.1);
  border-radius: 4px;
}
.message-list::-webkit-scrollbar-thumb:hover {
  background: rgba(0,0,0,0.2);
}

.message-item {
  background: rgba(255,255,255,0.4);
  padding: 16px;
  margin-bottom: 16px;
  border-radius: 12px;
  position: relative;
  transition: all 0.25s cubic-bezier(0.25, 0.8, 0.25, 1);
  border: 1px solid rgba(255,255,255,0.2);
}

.dark-mode .message-item {
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.05);
}

.message-item:hover {
  transform: translateY(-3px) scale(1.005);
  box-shadow: 0 4px 12px rgba(0,0,0,0.08);
  background: rgba(255,255,255,0.55);
}

.dark-mode .message-item:hover {
  background: rgba(255,255,255,0.08);
  box-shadow: 0 4px 12px rgba(0,0,0,0.25);
}

.msg-header {
  display: flex;
  justify-content: space-between;
  font-size: 0.9rem;
  opacity: 0.85;
  margin-bottom: 8px;
  align-items: center;
}

.msg-content {
  word-break: break-all;
  line-height: 1.5;
  font-size: 0.95rem;
}

.post-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
  background: rgba(255,255,255,0.2);
  padding: 20px;
  border-radius: 12px;
}

.input-nick {
  padding: 12px 14px;
  border-radius: 8px;
  border: 1px solid rgba(0,0,0,0.1);
  background: rgba(255,255,255,0.8);
  transition: all 0.3s;
  font-family: inherit;
}

textarea {
  padding: 12px 14px;
  border-radius: 8px;
  border: 1px solid rgba(0,0,0,0.1);
  background: rgba(255,255,255,0.8);
  resize: vertical;
  transition: all 0.3s;
  font-family: inherit;
  min-height: 80px;
}

.input-nick:focus,
textarea:focus {
  outline: none;
  background: #fff;
  border-color: var(--primary-color);
  box-shadow: 0 0 0 3px rgba(62, 175, 124, 0.2);
}

button {
  background: var(--primary-color);
  color: white;
  border: none;
  padding: 12px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  font-size: 1rem;
  letter-spacing: 0.5px;
  transition: all 0.25s;
  box-shadow: 0 2px 6px rgba(62, 175, 124, 0.3);
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(62, 175, 124, 0.4);
  filter: brightness(1.05);
}

button:active {
  transform: translateY(0);
}

button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  transform: none;
  box-shadow: none;
}

.delete-btn {
  background: transparent;
  color: #999;
  border: none;
  font-size: 1.2rem;
  padding: 4px 8px;
  margin-left: 10px;
  border-radius: 4px;
  transition: all 0.2s;
  box-shadow: none;
  width: auto;
  line-height: 1;
}

.delete-btn:hover {
  color: #ff4d4f;
  background: rgba(255, 77, 79, 0.1);
  transform: scale(1.1);
  box-shadow: none;
}

.empty {
  text-align: center;
  opacity: 0.6;
  padding: 30px;
  font-style: italic;
}
</style>
