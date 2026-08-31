<script setup>
import { ref, nextTick } from "vue";

const userInput = ref("");
const chatContainer = ref(null);
const chatMessages = ref([
  {
    role: "ai",
    content:
      "您好，我是您的企業級 IT 維運 AI 助理。我已連線至後端服務，隨時準備協助您進行故障排查與原因分析。",
    showHitl: false,
  },
]);

const scrollToBottom = async () => {
  await nextTick();
  if (chatContainer.value) {
    chatContainer.value.scrollTop = chatContainer.value.scrollHeight;
  }
};

const sendQuickPrompt = async (text) => {
  userInput.value = text;
  await sendMessage();
};

const sendMessage = async () => {
  const query = userInput.value.trim();
  if (!query) return;

  chatMessages.value.push({ role: "user", content: query });
  userInput.value = "";
  scrollToBottom();

  const loadingIndex = chatMessages.value.length;
  chatMessages.value.push({
    role: "ai",
    content: "正在調用工具排查中...",
    isLoading: true,
  });
  scrollToBottom();

  try {
    const response = await fetch("http://localhost:5153/api/ai-ops/chat", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ query: query }),
    });

    const data = await response.json();
    chatMessages.value.splice(loadingIndex, 1);

    if (data.success) {
      chatMessages.value.push({
        role: "ai",
        content: data.response,
        showHitl: true,
      });
    } else {
      chatMessages.value.push({
        role: "ai",
        content: "發生錯誤: " + data.error,
      });
    }
  } catch (err) {
    chatMessages.value.splice(loadingIndex, 1);
    chatMessages.value.push({
      role: "ai",
      content: "連線後端伺服器失敗，請確認後端是否正在運行。",
    });
  }

  scrollToBottom();
};

const triggerHitlAction = () => {
  if (
    confirm(
      "【安全性警告】您即將觸發遠端維運指令：重啟集點系統服務。\n此操作需要主管權限，確定要執行嗎？",
    )
  ) {
    alert("已送出安全執行請求，後端維運 API 已成功觸發！");
  }
};
</script>

<template>
  <!-- 整體外層背景：深色專業儀表板外框 -->
  <div
    class="bg-slate-900 text-slate-100 h-screen flex flex-col font-sans select-none"
  >
    <!-- 1. 頂部狀態燈儀表板 -->
    <header
      class="bg-slate-800 border-b border-slate-700 p-4 shadow-md flex justify-between items-center shrink-0"
    >
      <div class="flex items-center space-x-3">
        <span class="text-xl font-bold tracking-wider text-cyan-400"
          >🛡️ AI IT 運維指揮中心</span
        >
      </div>
      <div class="flex space-x-6 text-sm">
        <div class="flex items-center space-x-2">
          <span
            class="w-3 h-3 bg-emerald-500 rounded-full animate-pulse"
          ></span>
          <span class="text-slate-300">DB 連線: 正常</span>
        </div>
        <div class="flex items-center space-x-2">
          <span
            class="w-3 h-3 bg-emerald-500 rounded-full animate-pulse"
          ></span>
          <span class="text-slate-300">核心 API 回應率: 98.5%</span>
        </div>
        <div class="flex items-center space-x-2">
          <span
            class="w-3 h-3 bg-emerald-500 rounded-full animate-pulse"
          ></span>
          <span class="text-slate-300">Redis 快取: 正常</span>
        </div>
      </div>
    </header>

    <!-- 2. 主動告警 Banner -->
    <div
      class="bg-rose-950/80 border-l-4 border-rose-600 p-3 mx-6 mt-4 rounded-r-xl flex justify-between items-center shadow-lg shrink-0"
    >
      <div class="flex items-center space-x-3">
        <span class="text-rose-400 font-bold">🚨 [Alert 告警]</span>
        <span class="text-sm text-slate-200"
          >偵測到「集點系統 API」連續出現 500 內部伺服器錯誤！</span
        >
      </div>
      <div class="space-x-2">
        <button
          @click="sendQuickPrompt('今天集點系統 API 為什麼一直出現 500？')"
          class="bg-rose-600 hover:bg-rose-500 text-xs px-3.5 py-1.5 rounded-full font-medium transition text-white shadow"
        >
          分析此告警 Log
        </button>
        <button
          @click="
            sendQuickPrompt('請幫我查詢 ApiEndpoints 資料表中狀態為 500 的服務')
          "
          class="bg-slate-800 hover:bg-slate-700 text-xs px-3.5 py-1.5 rounded-full font-medium transition text-slate-200 border border-slate-700"
        >
          檢查資料庫狀態
        </button>
      </div>
    </div>

    <!-- 3. LINE 風格聊天主視窗 (聊天室背景改為經典淡藍色 bg-[#7293b8] 或 bg-[#b2c7d9]) -->
    <main
      class="flex-1 overflow-hidden p-6 flex flex-col max-w-5xl w-full mx-auto"
    >
      <!-- 對話紀錄區：LINE 經典淡藍色背景 -->
      <div
        ref="chatContainer"
        class="flex-1 bg-[#b2c7d9] border border-slate-700 rounded-2xl p-4 overflow-y-auto space-y-4 shadow-inner"
      >
        <div
          v-for="(msg, index) in chatMessages"
          :key="index"
          class="flex items-end space-x-2 my-2"
          :class="{ 'justify-end': msg.role === 'user' }"
        >
          <!-- AI 頭像 (左側) -->
          <div
            v-if="msg.role === 'ai'"
            class="bg-cyan-700 text-white rounded-full w-8 h-8 flex items-center justify-center font-bold text-xs shrink-0 shadow mb-1"
          >
            AI
          </div>

          <!-- LINE 風格氣泡框 -->
          <div
            class="p-3.5 max-w-3xl text-sm shadow space-y-3 leading-relaxed border"
            :class="{
              // 使用者訊息：靠右、LINE 經典綠色、文字白色
              'bg-[#06C755] border-[#05b34c] text-white rounded-2xl rounded-br-sm':
                msg.role === 'user',
              // AI 訊息：靠左、純白色氣泡（LINE 對方訊息風格）、文字深色
              'bg-white border-slate-200 text-slate-800 rounded-2xl rounded-bl-sm':
                msg.role === 'ai',
              'animate-pulse text-slate-500': msg.isLoading,
            }"
          >
            <div class="whitespace-pre-wrap">{{ msg.content }}</div>

            <!-- HITL 安全確認區 -->
            <div
              v-if="msg.showHitl"
              class="border-t border-slate-200 pt-3 mt-2 flex items-center justify-between"
            >
              <span class="text-xs text-amber-600 font-bold"
                >⚠️ 偵測到建議修復動作</span
              >
              <button
                @click="triggerHitlAction"
                class="bg-amber-600 hover:bg-amber-500 text-xs px-4 py-2 rounded-xl font-semibold transition text-white shadow-lg shadow-amber-900/30"
              >
                🚀 請求執行：重啟集點系統服務
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- 底部 LINE 風格輸入框與送出按鈕 -->
      <div
        class="mt-4 flex space-x-3 items-center shrink-0 bg-slate-800 p-2 rounded-2xl border border-slate-700 shadow-lg"
      >
        <input
          type="text"
          v-model="userInput"
          @keyup.enter="sendMessage"
          placeholder="輸入您的維運問題或指令..."
          class="flex-1 bg-transparent px-4 py-2 text-sm focus:outline-none text-slate-100 placeholder-slate-400"
        />
        <button
          @click="sendMessage"
          class="bg-[#06C755] hover:bg-[#05b34c] px-6 py-2.5 rounded-xl font-bold text-sm transition shadow-md text-white flex items-center justify-center"
        >
          傳送
        </button>
      </div>
    </main>
  </div>
</template>
