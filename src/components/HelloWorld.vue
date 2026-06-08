<template>
  <div class="container">
    <h1>🌿 抽象语录树洞</h1>
    
    <div class="quote-card" v-if="currentQuote">
      <div class="quote-text">{{ currentQuote.text || currentQuote }}</div>
      <div class="quote-meta" v-if="currentQuote.createdAt">
        📅 {{ formatTime(currentQuote.createdAt) }}
      </div>
    </div>
    <div class="quote-card placeholder" v-else>
      ✨ 点击下方按钮，召唤抽象语录 ✨
    </div>

    <div class="actions">
      <button @click="fetchRandomQuote" :disabled="loading" class="btn primary">
        {{ loading ? '加载中...' : '🍃 再来亿句' }}
      </button>
    </div>

    <div class="submit-area">
      <input
        v-model="newQuote"
        @keyup.enter="submitQuote"
        placeholder="写下你的抽象语录..."
        class="input"
        :disabled="submitting"
      />
      <button @click="submitQuote" :disabled="submitting || !newQuote.trim()" class="btn secondary">
        {{ submitting ? '注入中...' : '💧 注入树洞' }}
      </button>
    </div>

    <div v-if="message" :class="['message', messageType]">
      {{ message }}
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// ========== 配置你的 Worker 地址 ==========
const API_BASE_URL = 'https://quote-worker.jifang090.workers.dev'
// =======================================

const currentQuote = ref(null)
const newQuote = ref('')
const loading = ref(false)
const submitting = ref(false)
const message = ref('')
const messageType = ref('success')

// 格式化时间（兼容多种时间格式）
function formatTime(timestamp) {
  if (!timestamp) return ''
  const date = new Date(timestamp)
  if (isNaN(date.getTime())) return timestamp
  return date.toLocaleString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit'
  })
}

function showMessage(msg, type = 'success') {
  message.value = msg
  messageType.value = type
  setTimeout(() => {
    message.value = ''
  }, 2000)
}

async function fetchRandomQuote() {
  loading.value = true
  try {
    const res = await fetch(`${API_BASE_URL}/quotes/random`)
    if (!res.ok) throw new Error(`HTTP ${res.status}`)
    const data = await res.json()
    if (data.quote) {
      // 兼容后端直接返回字符串或对象
      currentQuote.value = typeof data.quote === 'string' 
        ? { text: data.quote, createdAt: data.createdAt } 
        : data.quote
    } else {
      currentQuote.value = { text: '虚空...数据库里啥也没有', createdAt: null }
    }
  } catch (err) {
    console.error('获取语录失败:', err)
    currentQuote.value = { text: '⚠️ 获取语录失败，请稍后重试', createdAt: null }
    showMessage('网络错误，无法获取语录', 'error')
  } finally {
    loading.value = false
  }
}

async function submitQuote() {
  const content = newQuote.value.trim()
  if (!content) return

  submitting.value = true
  try {
    const res = await fetch(`${API_BASE_URL}/quotes`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ quote: content })
    })
    const data = await res.json()
    if (data.success) {
      newQuote.value = ''
      showMessage('✅ 已注入赛博空间！', 'success')
      await fetchRandomQuote()
    } else {
      showMessage(data.message || '提交失败', 'error')
    }
  } catch (err) {
    console.error('提交语录失败:', err)
    showMessage('提交失败，请检查网络', 'error')
  } finally {
    submitting.value = false
  }
}

onMounted(() => {
  fetchRandomQuote()
})
</script>

<style scoped>
/* 蓝白主题 */
.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
  background: linear-gradient(135deg, #f0f9ff 0%, #e6f2fc 100%);
  color: #1e3a5f;
  font-family: 'Segoe UI', 'Roboto', system-ui, -apple-system, sans-serif;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1.8rem;
}

h1 {
  font-size: 2.2rem;
  color: #0a4b7a;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.05);
  letter-spacing: 1px;
  font-weight: 600;
  margin-bottom: 0.25rem;
}

.quote-card {
  background: white;
  border-radius: 28px;
  padding: 1.8rem;
  width: 100%;
  min-height: 200px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 0.8rem;
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.08), 0 8px 10px -6px rgba(0, 0, 0, 0.02);
  border: 1px solid rgba(59, 130, 246, 0.2);
  transition: transform 0.2s ease;
}

.quote-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 20px 30px -12px rgba(0, 100, 200, 0.15);
}

.quote-text {
  font-size: 1.35rem;
  line-height: 1.5;
  color: #1e293b;
  font-weight: 500;
  word-break: break-word;
  white-space: pre-wrap;
}

.quote-meta {
  font-size: 0.8rem;
  color: #6c8db0;
  border-top: 1px dashed #cbd5e1;
  padding-top: 0.6rem;
  margin-top: 0.2rem;
  text-align: right;
}

.placeholder {
  color: #7f9fc7;
  font-style: italic;
  text-align: center;
  justify-content: center;
  background: #f8fafc;
}

.actions {
  display: flex;
  gap: 1rem;
}

.btn {
  padding: 10px 28px;
  font-size: 1rem;
  font-family: inherit;
  font-weight: 500;
  cursor: pointer;
  border-radius: 40px;
  transition: all 0.2s;
  border: none;
  background: white;
  box-shadow: 0 1px 2px rgba(0,0,0,0.05);
}

.btn.primary {
  background: #1e88e5;
  color: white;
  box-shadow: 0 4px 6px -1px rgba(30, 136, 229, 0.3);
}

.btn.primary:hover:not(:disabled) {
  background: #0b5e9e;
  transform: scale(1.02);
  box-shadow: 0 6px 12px -2px rgba(30, 136, 229, 0.4);
}

.btn.secondary {
  background: #eef2ff;
  color: #1e88e5;
  border: 1px solid #b9d4f0;
}

.btn.secondary:hover:not(:disabled) {
  background: #e0e9ff;
  transform: scale(1.02);
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none;
}

.submit-area {
  display: flex;
  gap: 12px;
  width: 100%;
  max-width: 500px;
  margin-top: 0.5rem;
}

.input {
  flex: 1;
  background: white;
  color: #1e3a5f;
  border: 1px solid #b9d4f0;
  padding: 12px 18px;
  font-size: 1rem;
  font-family: inherit;
  outline: none;
  border-radius: 48px;
  transition: all 0.2s;
}

.input:focus {
  border-color: #1e88e5;
  box-shadow: 0 0 0 3px rgba(30, 136, 229, 0.2);
}

.input::placeholder {
  color: #8aadc9;
}

.message {
  position: fixed;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  padding: 10px 24px;
  border-radius: 60px;
  font-size: 0.9rem;
  font-weight: 500;
  background: white;
  box-shadow: 0 10px 15px -3px rgba(0,0,0,0.1);
  z-index: 1000;
  backdrop-filter: blur(4px);
}

.message.success {
  color: #0f5c3e;
  background: #e0f2fe;
  border-left: 4px solid #0f5c3e;
}

.message.error {
  color: #b91c1c;
  background: #fee2e2;
  border-left: 4px solid #b91c1c;
}

@media (max-width: 600px) {
  .container {
    padding: 1.5rem;
  }
  .quote-text {
    font-size: 1.1rem;
  }
  .submit-area {
    flex-direction: column;
  }
  .btn {
    width: 100%;
  }
}
</style>