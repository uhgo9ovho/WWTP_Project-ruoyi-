<template>
  <div class="dashboard-container">
    <!-- 可视化大屏内容 -->
    <div class="dashboard-header">
      <h1 class="dashboard-title">污水处理厂数据可视化大屏</h1>
      <div class="dashboard-time">{{ currentTime }}</div>
    </div>
    
    <div class="dashboard-content">
      <!-- 这里是您的可视化大屏内容区域 -->
      <!-- 您可以在这里添加各种图表、数据展示组件 -->
      
      <!-- 示例：预留的内容区域 -->
      <div class="content-placeholder">
        <div class="placeholder-item" @click="toDataAnalysis">
          <h3>数据分析</h3>
        </div>
        
        <div class="placeholder-item" @click="toComprehensiveManagement">
          <h3>综合管理</h3>
        </div>
        
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import useAppStore from '@/store/modules/app'
// 响应式数据
const currentTime = ref('')
let timeInterval = null
const appStore = useAppStore();
// 更新时间方法
const updateTime = () => {
  const now = new Date()
  currentTime.value = now.toLocaleString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit',
    second: '2-digit'
  })
}
const router = useRouter()
const toDataAnalysis = () => {
  // 设置数据分析模式，只显示数据相关菜单
  router.push({ path: '/ProductionData' })
  const dataTopNavList = ['返回主页','生产数据','能耗药耗数据', '运维数据']
  appStore.setTopNavList(dataTopNavList)
  sessionStorage.setItem('navigationMode', JSON.stringify(dataTopNavList))
}
const toComprehensiveManagement = () => {
  // 设置综合管理模式，显示管理相关菜单
  router.push({ path: '/Management/EquipmentManagement/ProcessEquipment' })
  const comprehensiveManagement = ['返回主页','设备管理', '预警管理', '工单管理', '检验管理', '排班管理', '系统管理', '通知公告'];
  appStore.setTopNavList(comprehensiveManagement)
  sessionStorage.setItem('navigationMode', JSON.stringify(comprehensiveManagement))
}
// 组件挂载时
onMounted(() => {
  
  updateTime()
  // 每秒更新时间
  timeInterval = setInterval(() => {
    updateTime()
  }, 1000)
})

// 组件卸载时
onUnmounted(() => {
  if (timeInterval) {
    clearInterval(timeInterval)
  }
})
</script>

<style lang="scss" scoped>
.dashboard-container {
  width: 100%;
  height: 100vh;
  background: linear-gradient(135deg, #0c1445 0%, #1a237e 50%, #0c1445 100%);
  color: #ffffff;
  overflow: hidden;
  position: relative;
}

.dashboard-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 40px;
  background: rgba(0, 0, 0, 0.3);
  border-bottom: 2px solid rgba(0, 255, 255, 0.3);
}

.dashboard-title {
  font-size: 28px;
  font-weight: bold;
  background: linear-gradient(45deg, #00ffff, #0099ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin: 0;
  text-shadow: 0 0 10px rgba(0, 255, 255, 0.5);
}

.dashboard-time {
  font-size: 18px;
  color: #00ffff;
  font-family: 'Courier New', monospace;
  text-shadow: 0 0 5px rgba(0, 255, 255, 0.7);
}

.dashboard-content {
  padding: 40px;
  height: calc(100vh - 120px);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.content-placeholder {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 30px;
  width: 100%;
  max-width: 1200px;
  height: 100%;
}

.placeholder-item {
  background: rgba(0, 0, 0, 0.4);
  border: 2px solid rgba(0, 255, 255, 0.3);
  border-radius: 10px;
  padding: 30px;
  text-align: center;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  transition: all 0.3s ease;
  backdrop-filter: blur(10px);
  
  &:hover {
    border-color: rgba(0, 255, 255, 0.6);
    box-shadow: 0 0 20px rgba(0, 255, 255, 0.3);
    transform: translateY(-5px);
  }
  
  h3 {
    font-size: 20px;
    margin-bottom: 15px;
    color: #00ffff;
    text-shadow: 0 0 5px rgba(0, 255, 255, 0.5);
  }
  
  p {
    font-size: 14px;
    color: rgba(255, 255, 255, 0.8);
    line-height: 1.6;
  }
}

/* 动画效果 */
@keyframes glow {
  0%, 100% {
    box-shadow: 0 0 5px rgba(0, 255, 255, 0.2);
  }
  50% {
    box-shadow: 0 0 20px rgba(0, 255, 255, 0.4);
  }
}

.dashboard-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-image: 
    radial-gradient(circle at 20% 20%, rgba(0, 255, 255, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 80% 80%, rgba(0, 153, 255, 0.1) 0%, transparent 50%),
    radial-gradient(circle at 40% 60%, rgba(0, 255, 255, 0.05) 0%, transparent 50%);
  pointer-events: none;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .dashboard-header {
    flex-direction: column;
    gap: 10px;
    padding: 15px 20px;
  }
  
  .dashboard-title {
    font-size: 20px;
  }
  
  .dashboard-time {
    font-size: 14px;
  }
  
  .content-placeholder {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .dashboard-content {
    padding: 20px;
  }
}
</style>