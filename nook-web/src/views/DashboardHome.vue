<template>
  <div class="dashboard-module">
    <div class="ambient-glow glow-1"></div>
    <div class="ambient-glow glow-2"></div>

    <div class="dashboard-content">
      <div class="dashboard-header">
        <div class="header-text">
          <h1>Dashboard</h1>
          <p class="subtitle">欢迎回来，查看您的追剧数据概览</p>
        </div>
        <button class="manage-btn" @click="$router.push('/home/tv-shows')">
          管理剧集 <span>→</span>
        </button>
      </div>

      <div v-if="isLoading" class="glass-card state-box">
        <div class="spinner"></div> <span>数据加载中...</span>
      </div>

      <div v-else-if="loadError" class="glass-card state-box empty">
        <p>{{ loadError }}</p>
        <button class="primary-btn" @click="loadDashboard">重新加载</button>
      </div>

      <template v-else>
        <div v-if="showCount === 0" class="glass-card state-box empty">
          <p>暂无数据，快去添加第一部剧集吧！</p>
          <button class="primary-btn" @click="$router.push('/home/tv-shows')">去添加</button>
        </div>

        <div v-else>
          <div class="stats-section">
            <TvStatsOverview 
              :status-counts="statusCounts"
              :progress-stats="progressStats"
            />
          </div>

          <div class="glass-card heatmap-section-card">
            <div class="card-header">
              <div class="title-with-select">
                <h2>观影活跃度</h2>
                <select v-model="heatmapYearMode" class="glass-selector" aria-label="活跃度年份范围">
                  <option value="rolling">最近一年</option>
                  <option v-for="year in availableYears" :key="year" :value="year">
                    {{ year }} 年
                  </option>
                </select>
              </div>

              <div class="header-legend">
                <span class="legend-text">Less</span>
                <div class="legend-dots">
                  <div class="dot l-0"></div>
                  <div class="dot l-1"></div>
                  <div class="dot l-2"></div>
                  <div class="dot l-3"></div>
                  <div class="dot l-4"></div>
                </div>
                <span class="legend-text">More</span>
              </div>
            </div>
            
            <div class="card-body">
              <TvHeatmap :activities="historyData" :year-mode="heatmapYearMode" />
            </div>
          </div>
        </div>
      </template>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { updateTheme } from '@/store';
import { fetchShowStatsApi, fetchTvActivityApi } from '@/api/shows';
import { getApiErrorMessage } from '@/api/errors';
import { getAuthUserId } from '@/auth';
import { getCurrentTimeZone } from '@/utils/dateUtils';

import TvStatsOverview from '@/components/home/TvStatsOverview.vue';
import TvHeatmap from '@/components/home/TvHeatmap.vue';

const historyData = ref({});
const isLoading = ref(true);
const loadError = ref('');
const showCount = ref(0);
const statusCounts = ref({ watching: 0, watched: 0, wish: 0, dropped: 0 });
const progressStats = ref({ watched: 0, total: 0, lag: 0, percent: 0 });
const heatmapYearMode = ref('rolling');

let dashboardRequestId = 0;
let lastSilentRefreshAt = 0;
const FOCUS_REFRESH_COOLDOWN_MS = 3000;

const availableYears = computed(() => {
  const years = new Set();
  const currentYear = new Date().getFullYear();

  for (let y = currentYear; y >= currentYear - 5; y--) {
    years.add(y);
  }

  if (historyData.value) {
    Object.keys(historyData.value).forEach(dateStr => {
      const year = parseInt(dateStr.substring(0, 4), 10);
      if (!isNaN(year)) years.add(year);
    });
  }

  return Array.from(years).sort((a, b) => b - a);
});

const loadDashboard = async (options = {}) => {
  if (!getAuthUserId()) return;
  const silent = Boolean(options?.silent);
  const requestId = ++dashboardRequestId;

  if (!silent) {
    isLoading.value = true;
    loadError.value = '';
  }

  try {
    const [statsResponse, activityResponse] = await Promise.all([
      fetchShowStatsApi(),
      fetchTvActivityApi(getCurrentTimeZone())
    ]);
    if (requestId !== dashboardRequestId) return;

    showCount.value = statsResponse.data.showCount;
    statusCounts.value = statsResponse.data.statusCounts;
    progressStats.value = statsResponse.data.progressStats;
    historyData.value = Object.fromEntries(
      (activityResponse.data || [])
        .filter(item => Number(item.count) > 0)
        .map(item => [item.date, Number(item.count)])
    );
    loadError.value = '';
  } catch (err) {
    if (requestId !== dashboardRequestId) return;
    console.error('Dashboard load failed:', err);
    if (!silent) {
      loadError.value = getApiErrorMessage(err, 'Dashboard 数据加载失败');
    }
  } finally {
    if (!silent && requestId === dashboardRequestId) {
      isLoading.value = false;
    }
  }
};

// 收到 TvTrackerView 异步 flush 保存完成信号后立即静默刷新
const handleActivityChanged = () => {
  lastSilentRefreshAt = Date.now();
  loadDashboard({ silent: true });
};

// 从 Obsidian 或其他窗口切回 Dashboard 时自动静默同步热力图
const handleFocusRefresh = () => {
  if (document.visibilityState !== 'visible') return;
  if (Date.now() - lastSilentRefreshAt < FOCUS_REFRESH_COOLDOWN_MS) return;
  lastSilentRefreshAt = Date.now();
  loadDashboard({ silent: true });
};

onMounted(() => {
  updateTheme('#f5f7fa');
  loadDashboard();
  window.addEventListener('nook:tv-activity-changed', handleActivityChanged);
  window.addEventListener('focus', handleFocusRefresh);
  document.addEventListener('visibilitychange', handleFocusRefresh);
});

onUnmounted(() => {
  window.removeEventListener('nook:tv-activity-changed', handleActivityChanged);
  window.removeEventListener('focus', handleFocusRefresh);
  document.removeEventListener('visibilitychange', handleFocusRefresh);
});
</script>

<style scoped>
/* 整个模块基础与环境光底色 */
.dashboard-module { 
  position: relative;
  min-height: 100vh;
  padding: 40px 60px; 
  background-color: #f5f7fa;
  overflow: hidden;
}

/* ★ 高级感环境光球：给毛玻璃提供柔和的色彩折射 */
.ambient-glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  z-index: 0;
  opacity: 0.6;
  pointer-events: none;
}
.glow-1 {
  top: -100px;
  left: -50px;
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, rgba(219, 234, 254, 0.8) 0%, rgba(255,255,255,0) 70%); /* 柔和浅蓝 */
}
.glow-2 {
  bottom: -150px;
  right: 10%;
  width: 500px;
  height: 500px;
  background: radial-gradient(circle, rgba(243, 232, 255, 0.7) 0%, rgba(255,255,255,0) 70%); /* 柔和浅紫 */
}

/* 内容层提上去 */
.dashboard-content {
  position: relative;
  max-width: 1200px; 
  margin: 0 auto;
  z-index: 1;
}

.dashboard-header { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 30px; }
.dashboard-header h1 { font-size: 2.4rem; font-weight: 800; color: #1e293b; margin: 0 0 6px 0; letter-spacing: -1px; }
.subtitle { color: #64748b; font-size: 1.05rem; margin: 0; }

.manage-btn { 
  background: rgba(255, 255, 255, 0.4); 
  border: 1px solid rgba(255, 255, 255, 0.6); 
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  color: #3b82f6; font-weight: 600; font-size: 0.95rem; 
  cursor: pointer; display: flex; align-items: center; gap: 6px; 
  padding: 8px 16px; border-radius: 12px; transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); 
  box-shadow: 0 2px 10px rgba(0,0,0,0.02);
}
.manage-btn:hover { background: rgba(255, 255, 255, 0.8); transform: translateY(-2px); box-shadow: 0 4px 15px rgba(0,0,0,0.05); }
.manage-btn span { transition: transform 0.2s; }
.manage-btn:hover span { transform: translateX(3px); }

/* ★ 核心：通用毛玻璃卡片样式 */
.glass-card {
  background: rgba(255, 255, 255, 0.55);
  backdrop-filter: blur(24px) saturate(160%);
  -webkit-backdrop-filter: blur(24px) saturate(160%);
  border: 1px solid rgba(255, 255, 255, 0.8);
  border-radius: 24px;
  box-shadow: 0 10px 40px -10px rgba(0, 0, 0, 0.05);
}

.stats-section { margin-bottom: 24px; }
.heatmap-section-card { padding: 30px; }

/* 头部与选择器 */
.card-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.title-with-select { display: flex; align-items: center; gap: 16px; }
.title-with-select h2 { font-size: 1.15rem; font-weight: 700; color: #1e293b; margin: 0; }

.glass-selector {
  appearance: none;
  background-color: rgba(255, 255, 255, 0.4);
  background-image: url('data:image/svg+xml;utf8,<svg fill="none" stroke="%23475569" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>');
  background-repeat: no-repeat; background-position: right 10px center; background-size: 14px;
  border: 1px solid rgba(255, 255, 255, 0.6);
  border-radius: 10px;
  padding: 6px 36px 6px 14px;
  font-size: 0.85rem; font-weight: 600; color: #334155;
  cursor: pointer; outline: none; transition: all 0.3s;
  backdrop-filter: blur(10px);
}
.glass-selector:hover, .glass-selector:focus {
  background-color: rgba(255, 255, 255, 0.7);
  border-color: rgba(255, 255, 255, 0.9);
  box-shadow: 0 4px 12px rgba(0,0,0,0.03);
}

/* 图例 */
.header-legend { display: flex; align-items: center; gap: 8px; font-size: 0.75rem; color: #64748b; font-weight: 500; }
.legend-dots { display: flex; gap: 4px; }
.dot { width: 10px; height: 10px; border-radius: 3px; }
.l-0 { background-color: rgba(235, 237, 240, 0.6); border: 1px solid rgba(255,255,255,0.4); } 
.l-1 { background-color: #bfdbfe; } .l-2 { background-color: #60a5fa; } .l-3 { background-color: #3b82f6; } .l-4 { background-color: #1e40af; }

/* 状态框 */
.state-box { padding: 60px; text-align: center; color: #64748b; margin-top: 20px; font-weight: 500; display: flex; flex-direction: column; align-items: center; gap: 12px;}
.primary-btn { margin-top: 15px; background: #1e293b; color: #fff; border: none; padding: 10px 28px; border-radius: 12px; cursor: pointer; font-weight: 600; transition: all 0.3s; box-shadow: 0 4px 15px rgba(30, 41, 59, 0.2); }
.primary-btn:hover { background: #0f172a; transform: translateY(-2px); box-shadow: 0 6px 20px rgba(30, 41, 59, 0.3); }

.spinner { width: 28px; height: 28px; border: 3px solid rgba(59, 130, 246, 0.2); border-top: 3px solid #3b82f6; border-radius: 50%; animation: spin 1s cubic-bezier(0.4, 0, 0.2, 1) infinite; }
@keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

@media (max-width: 768px) { .dashboard-module { padding: 72px 20px 20px; } .dashboard-header { flex-direction: column; align-items: flex-start; gap: 10px; } }
</style>
