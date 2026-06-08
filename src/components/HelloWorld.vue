<template>
  <div class="container">
    <h1>抽象语录树洞</h1>

    <div class="quote-card">
      <p v-if="currentQuote" class="quote-text">{{ currentQuote }}</p>
      <p v-else class="quote-text placeholder">✨ 点击下方按钮，召唤抽象语录 ✨</p>
    </div>

    <div class="actions">
      <button @click="fetchRandomQuote" :disabled="loading" class="btn primary">
        {{ loading ? '加载中...' : '再来亿句' }}
      </button>
    </div>

    <div class="submit-area">
      <input
        v-model="newQuote"
        @keyup.enter="submitQuote"
        placeholder="输入你的抽象语录..."
        class="input"
        :disabled="submitting"
      />
      <button @click="submitQuote" :disabled="submitting || !newQuote.trim()" class="btn secondary">
        {{ submitting ? '提交中...' : '注入赛博空间' }}
      </button>
    </div>

    <div v-if="message" :class="['message', messageType]">
      {{ message }}
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// ！！！！！！只需要改这一行 ！！！！！！
const API_BASE_URL = 'https://quote-worker.jifang090.workers.dev'
// ！！！！！！改成你的 Worker 地址 ！！！！！！

const currentQuote = ref('')
const newQuote = ref('')
const loading = ref(false)
const submitting = ref(false)
const message = ref('')
const messageType = ref('success')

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
    currentQuote.value = data.quote || '虚空...数据库里啥也没有'
  } catch (err) {
    console.error('获取语录失败:', err)
    currentQuote.value = '⚠️ 获取语录失败，请稍后重试'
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
.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
  background-color: #000;
  color: #0f0;
  font-family: 'Courier New', monospace;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 1.5rem;
}

h1 {
  font-size: 2.2rem;
  text-shadow: 0 0 8px #0f0;
  letter-spacing: 2px;
  margin-bottom: 0.5rem;
}

.quote-card {
  background: #0a0a0a;
  border: 1px solid #0f0;
  padding: 1.8rem;
  border-radius: 12px;
  width: 100%;
  min-height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 0 15px rgba(0, 255, 0, 0.1);
}

.quote-text {
  font-size: 1.3rem;
  line-height: 1.6;
  text-align: center;
  word-break: break-word;
}

.placeholder {
  opacity: 0.6;
  font-style: italic;
}

.actions {
  display: flex;
  gap: 1rem;
}

.btn {
  padding: 10px 24px;
  font-size: 1rem;
  font-family: inherit;
  font-weight: bold;
  cursor: pointer;
  border: 1px solid #0f0;
  background: transparent;
  transition: all 0.2s ease;
  border-radius: 30px;
}

.btn.primary {
  background: #0f0;
  color: #000;
}

.btn.primary:hover:not(:disabled) {
  background: #0f0;
  box-shadow: 0 0 12px #0f0;
  transform: scale(1.02);
}

.btn.secondary {
  background: transparent;
  color: #0f0;
}

.btn.secondary:hover:not(:disabled) {
  background: #1a3a1a;
  box-shadow: 0 0 6px #0f0;
}

.btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

.submit-area {
  display: flex;
  gap: 12px;
  width: 100%;
  max-width: 500px;
  margin-top: 1rem;
}

.input {
  flex: 1;
  background: #111;
  color: #0f0;
  border: 1px solid #0f0;
  padding: 12px 16px;
  font-size: 1rem;
  font-family: inherit;
  outline: none;
  border-radius: 30px;
}

.input:focus {
  box-shadow: 0 0 8px #0f0;
}

.message {
  position: fixed;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%);
  padding: 8px 20px;
  border-radius: 40px;
  font-size: 0.9rem;
  font-weight: bold;
  background: #111;
  border: 1px solid;
  z-index: 1000;
}

.message.success {
  color: #0f0;
  border-color: #0f0;
  background: #0a1a0a;
}

.message.error {
  color: #f66;
  border-color: #f66;
  background: #2a0a0a;
}

@media (max-width: 600px) {
  .container {
    padding: 1.5rem;
  }
  .quote-text {
    font-size: 1rem;
  }
  .submit-area {
    flex-direction: column;
  }
  .btn {
    width: 100%;
  }
}
</style>