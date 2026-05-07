<template>
  <div class="role-select-page">
    <!-- 背景网格纹理层 -->
    <div class="bg-grid"></div>
    <div class="bg-radial"></div>

    <!-- 主内容区 -->
    <div class="content-wrapper">
      <!-- 标题区域 -->
      <header class="page-header">
        <div class="brand-mark">
          <span class="brand-icon">◆</span>
          <span class="brand-text">MIRACLE</span>
        </div>
        <h1 class="page-title">选择您的工作角色</h1>
        <p class="page-subtitle">请选择对应身份进入工作台</p>
      </header>

      <!-- 角色卡片网格 -->
      <div class="roles-grid">
        <div
          v-for="(role, index) in roles"
          :key="role.id"
          class="role-card"
          :class="{ 'is-selected': selectedRole === role.id }"
          :style="{ animationDelay: `${index * 120 + 200}ms` }"
          @click="selectRole(role.id)"
        >
          <!-- 顶部光带 -->
          <div class="card-light-bar"></div>

          <!-- 卡片内容 -->
          <div class="card-body">
            <div class="card-icon">
              <el-icon :size="36">
                <component :is="role.icon" />
              </el-icon>
            </div>
            <h3 class="card-title">{{ role.name }}</h3>
            <p class="card-desc">{{ role.desc }}</p>
          </div>

          <!-- 底部操作区 -->
          <div class="card-footer">
            <el-button
              :type="selectedRole === role.id ? 'primary' : 'default'"
              class="enter-btn"
              @click.stop="enterWorkspace(role)"
            >
              进入工作台
              <el-icon class="btn-arrow"><ArrowRight /></el-icon>
            </el-button>
          </div>
        </div>
      </div>

      <!-- 底部辅助入口 -->
      <footer class="page-footer">
        <a class="back-link" @click="backToLogin">
          <el-icon><ArrowLeft /></el-icon>
          <span>返回登录</span>
        </a>
      </footer>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import {
  Monitor,
  DataAnalysis,
  Checked,
  Setting,
  ArrowRight,
  ArrowLeft
} from '@element-plus/icons-vue'

const router = useRouter()
const selectedRole = ref(null)

// 角色配置数据 — 新增角色只需在此数组中追加一项
const roles = ref([
  {
    id: 'engineer',
    name: '研发工程师',
    icon: 'Monitor',
    desc: '参与整车研发设计，管理技术文档与工程任务，协同推进项目里程碑',
    route: '/workspace/engineer'
  },
  {
    id: 'pm',
    name: '产品经理',
    icon: 'DataAnalysis',
    desc: '管理产品需求与版本规划，跟踪项目进度，协调跨部门资源',
    route: '/workspace/pm'
  },
  {
    id: 'tester',
    name: '测试工程师',
    icon: 'Checked',
    desc: '执行测试验证与质量管控，管理测试用例，输出测试报告与缺陷追踪',
    route: '/workspace/tester'
  },
  {
    id: 'admin',
    name: '系统管理员',
    icon: 'Setting',
    desc: '平台配置与权限管理，维护系统运行状态，管理组织架构与用户账号',
    route: '/workspace/admin'
  }
])

// 选中角色
function selectRole(roleId) {
  selectedRole.value = roleId
}

// 进入工作台 — 跳转对应路由
// TODO: 实际项目中可在此处调用接口切换角色：await api.switchRole(role.id)
function enterWorkspace(role) {
  if (!role) return
  selectedRole.value = role.id
  router.push(role.route)
}

// 返回登录页
// TODO: 实际项目中需清除 token/session
function backToLogin() {
  router.push('/login')
}
</script>

<style scoped>
/* ==================== CSS Variables ==================== */
.role-select-page {
  --miracle-primary: #165DFF;
  --miracle-primary-light: #E8F3FF;
  --miracle-primary-dark: #0E42D2;
  --miracle-bg: #F7F8FA;
  --miracle-card-bg: #FFFFFF;
  --miracle-text-primary: #1D2129;
  --miracle-text-secondary: #4E5969;
  --miracle-text-tertiary: #86909C;
  --miracle-border: #E5E6EB;
  --miracle-shadow: rgba(22, 93, 255, 0.08);
  --miracle-glow: rgba(22, 93, 255, 0.25);
}

/* ==================== Page Container ==================== */
.role-select-page {
  position: relative;
  min-height: 100vh;
  background: var(--miracle-bg);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'Noto Sans SC', 'Microsoft YaHei', sans-serif;
}

/* 背景网格纹理 — 模拟工程图纸 */
.bg-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(22, 93, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(22, 93, 255, 0.03) 1px, transparent 1px);
  background-size: 48px 48px;
  pointer-events: none;
}

/* 顶部径向渐变 */
.bg-radial {
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 50% 0%, rgba(22, 93, 255, 0.04) 0%, transparent 60%);
  pointer-events: none;
}

/* ==================== Content Wrapper ==================== */
.content-wrapper {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 1080px;
  padding: 60px 40px;
}

/* ==================== Header ==================== */
.page-header {
  text-align: center;
  margin-bottom: 56px;
}

.brand-mark {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
  font-family: 'Orbitron', 'DIN Alternate', 'Courier New', monospace;
  font-size: 13px;
  font-weight: 700;
  letter-spacing: 4px;
  color: var(--miracle-primary);
  text-transform: uppercase;
}

.brand-icon {
  font-size: 10px;
}

.page-title {
  font-size: 28px;
  font-weight: 600;
  color: var(--miracle-text-primary);
  margin: 0 0 10px;
  letter-spacing: -0.5px;
}

.page-subtitle {
  font-size: 15px;
  color: var(--miracle-text-tertiary);
  margin: 0;
}

/* ==================== Roles Grid ==================== */
.roles-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}

@media (max-width: 1100px) {
  .roles-grid {
    grid-template-columns: repeat(2, 1fr);
    max-width: 600px;
    margin: 0 auto;
  }
}

@media (max-width: 600px) {
  .roles-grid {
    grid-template-columns: 1fr;
    max-width: 320px;
  }
}

/* ==================== Role Card ==================== */
.role-card {
  position: relative;
  background: var(--miracle-card-bg);
  border: 1px solid var(--miracle-border);
  border-radius: 12px;
  cursor: pointer;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  animation: cardEnter 0.6s cubic-bezier(0.16, 1, 0.3, 1) both;
}

@keyframes cardEnter {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.role-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 40px var(--miracle-shadow), 0 4px 12px rgba(0, 0, 0, 0.04);
  border-color: rgba(22, 93, 255, 0.2);
}

.role-card.is-selected {
  border-color: var(--miracle-primary);
  box-shadow: 0 0 0 2px var(--miracle-glow), 0 12px 40px var(--miracle-shadow);
  transform: translateY(-4px);
}

/* 顶部光带 */
.card-light-bar {
  height: 3px;
  background: linear-gradient(90deg, transparent, var(--miracle-primary), transparent);
  opacity: 0.35;
  transition: opacity 0.3s ease;
}

.role-card:hover .card-light-bar,
.role-card.is-selected .card-light-bar {
  opacity: 1;
}

/* 卡片主体 */
.card-body {
  padding: 28px 24px 20px;
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.card-icon {
  width: 64px;
  height: 64px;
  border-radius: 16px;
  background: var(--miracle-primary-light);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 18px;
  color: var(--miracle-primary);
  transition: all 0.3s ease;
}

.role-card.is-selected .card-icon {
  background: var(--miracle-primary);
  color: #fff;
}

.card-title {
  font-size: 16px;
  font-weight: 600;
  color: var(--miracle-text-primary);
  margin: 0 0 8px;
}

.card-desc {
  font-size: 13px;
  line-height: 1.6;
  color: var(--miracle-text-tertiary);
  margin: 0;
}

/* 卡片底部 */
.card-footer {
  padding: 16px 24px 24px;
}

.enter-btn {
  width: 100%;
  border-radius: 8px;
  font-size: 14px;
  height: 38px;
  transition: all 0.25s ease;
}

.btn-arrow {
  margin-left: 4px;
  transition: transform 0.25s ease;
}

.enter-btn:hover .btn-arrow {
  transform: translateX(3px);
}

/* ==================== Footer ==================== */
.page-footer {
  margin-top: 48px;
  text-align: center;
}

.back-link {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  color: var(--miracle-text-tertiary);
  cursor: pointer;
  transition: color 0.2s ease;
  text-decoration: none;
}

.back-link:hover {
  color: var(--miracle-primary);
}
</style>
