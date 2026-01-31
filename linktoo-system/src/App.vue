<template>
  <div class="app-container">
    <!-- 手机端横屏提示层 -->
    <div v-if="isMobile && !isLandscape" class="landscape-tip">
      <div class="tip-content">
        <div class="tip-icon">📱</div>
        <p>请横屏使用以获得最佳体验</p>
        <div class="rotate-animation"></div>
      </div>
    </div>

    <!-- 主内容区 -->
    <div class="main-wrapper" :class="{ 'mobile-hidden': isMobile && !isLandscape }">
      <!-- 顶部导航栏 -->
      <header class="top-header">
        <div class="logo">
          <span class="logo-text">联拓图文</span>
          <span class="logo-subtext">LINKTOO</span>
        </div>
        <h1 class="title">管理系统</h1>
        <div class="user-info">Kitten | 麻菇</div>
      </header>

      <div class="content-wrapper">
        <!-- 左侧导航菜单 -->
        <aside class="sidebar">
          <div class="nav-group">
            <div class="nav-title">客户管理</div>
            <button 
              v-for="item in menuList" 
              :key="item.key"
              class="nav-btn"
              :class="{ active: activeKey === item.key }"
              @click="activeKey = item.key"
            >
              {{ item.name }}
            </button>
          </div>
          <div class="sidebar-footer">
            <div class="footer-icons">
              <span class="icon">📊</span>
              <span class="icon">⚙️</span>
              <span class="icon">📞</span>
              <span class="icon">🔍</span>
              <span class="icon">📤</span>
            </div>
          </div>
        </aside>

        <!-- 右侧内容区域 -->
        <main class="content">
          <div class="breadcrumbs">首页 / 客户管理</div>
          <div class="content-card">
            <div class="info-item">
              <label>编号:</label>
              <span>{{ pageData.number }}</span>
            </div>
            <div class="info-item">
              <label>用户:</label>
              <span>{{ pageData.user }}</span>
            </div>
            <div class="info-item">
              <label>分组:</label>
              <span>{{ pageData.group }}</span>
            </div>
            <div class="info-item">
              <label>账户余额:</label>
              <span>{{ pageData.balance }}</span>
            </div>
          </div>
        </main>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, onUnmounted } from 'vue'

// 导航菜单数据
const menuList = [
  { key: 'whiteList', name: '会员白名单' },
  { key: 'billQuery', name: '消费单查询' },
  { key: 'reconciliation', name: '对账' },
  { key: 'reconciliationHistory', name: '对账历史' }
]

// 当前激活的导航
const activeKey = ref('whiteList')

// 页面数据
const pageData = reactive({
  number: '102-10000',
  user: '长春五洲联拓图文科技有限公司',
  group: '记账客户',
  balance: ''
})

// 响应式判断
const isMobile = ref(false)
const isLandscape = ref(true)

// 检测窗口尺寸和屏幕方向
const checkScreen = () => {
  isMobile.value = window.innerWidth < 768
  isLandscape.value = window.innerWidth > window.innerHeight
}

// 生命周期钩子
onMounted(() => {
  checkScreen()
  window.addEventListener('resize', checkScreen)
  window.addEventListener('orientationchange', checkScreen)
})

onUnmounted(() => {
  window.removeEventListener('resize', checkScreen)
  window.removeEventListener('orientationchange', checkScreen)
})
</script>

<style scoped>
/* 全局重置 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.app-container {
  width: 100vw;
  height: 100vh;
  background: #f5f7fa;
  overflow: hidden;
}

/* 横屏提示 */
.landscape-tip {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
  color: white;
  flex-direction: column;
}

.tip-content {
  text-align: center;
}

.tip-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.rotate-animation {
  width: 60px;
  height: 60px;
  border: 4px solid #fff;
  border-top-color: transparent;
  border-radius: 50%;
  animation: rotate 1.5s linear infinite;
  margin: 1rem auto;
}

@keyframes rotate {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

/* 主内容区（手机竖屏时隐藏） */
.mobile-hidden {
  display: none;
}

/* 顶部导航 */
.top-header {
  height: 60px;
  background: #1677ff;
  color: white;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 8px;
}

.logo-text {
  font-size: 1.2rem;
  font-weight: bold;
}

.logo-subtext {
  font-size: 0.8rem;
  opacity: 0.9;
}

.title {
  font-size: 1.3rem;
  font-weight: 500;
}

.user-info {
  font-size: 0.9rem;
}

/* 内容容器 */
.content-wrapper {
  display: flex;
  height: calc(100vh - 60px);
}

/* 左侧侧边栏 */
.sidebar {
  width: 180px;
  background: #1677ff;
  color: white;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.nav-group {
  padding: 10px 0;
}

.nav-title {
  background: #0f5cc1;
  padding: 10px 15px;
  font-weight: 500;
  font-size: 0.95rem;
}

.nav-btn {
  width: 100%;
  border: none;
  background: transparent;
  color: white;
  padding: 12px 15px;
  text-align: left;
  cursor: pointer;
  transition: background 0.3s;
  font-size: 0.9rem;
}

.nav-btn:hover {
  background: #0f5cc1;
}

.nav-btn.active {
  background: white;
  color: #1677ff;
  font-weight: 500;
}

.sidebar-footer {
  padding: 10px;
  border-top: 1px solid #0f5cc1;
}

.footer-icons {
  display: flex;
  justify-content: space-around;
}

.icon {
  font-size: 1.2rem;
  cursor: pointer;
  opacity: 0.8;
  transition: opacity 0.3s;
}

.icon:hover {
  opacity: 1;
}

/* 右侧内容 */
.content {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
}

.breadcrumbs {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 15px;
}

.content-card {
  background: white;
  border-radius: 4px;
  padding: 25px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
}

.info-item {
  display: flex;
  padding: 12px 0;
  border-bottom: 1px solid #f0f0f0;
  gap: 10px;
}

.info-item label {
  color: #666;
  font-weight: 500;
  min-width: 80px;
}

.info-item span {
  color: #333;
}

/* 响应式适配 */
@media (max-width: 768px) {
  .sidebar {
    width: 140px;
  }

  .top-header {
    padding: 0 10px;
  }

  .title {
    font-size: 1.1rem;
  }

  .content {
    padding: 10px;
  }

  .content-card {
    padding: 15px;
  }
}
</style>