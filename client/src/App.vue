<template>
  <div class="app">
    <!-- --sidebar-current-width drives the grid's first column (see styles) -->
    <div class="app-shell" :style="{ '--sidebar-current-width': sidebarWidth }">
      <AppSidebar
        :items="navItems"
        :open="menuOpen"
        :collapsed="sidebarCollapsed"
        :brand-mark="brandMark"
        :toggle-label="sidebarCollapsed ? t('nav.expandSidebar') : t('nav.collapseSidebar')"
        @close="menuOpen = false"
        @toggle="toggleSidebar"
      >
        <template #brand>
          <h1>{{ t('nav.companyName') }}</h1>
          <span class="subtitle">{{ t('nav.subtitle') }}</span>
        </template>
        <template #footer>
          <LanguageSwitcher />
          <ProfileMenu
            @show-profile-details="showProfileDetails = true"
            @show-tasks="showTasks = true"
          />
        </template>
      </AppSidebar>

      <div class="app-main">
        <header class="app-header">
          <button
            class="menu-button"
            type="button"
            aria-label="Open navigation menu"
            :aria-expanded="menuOpen"
            @click="menuOpen = true"
          >
            <svg width="20" height="20" viewBox="0 0 20 20" fill="none" aria-hidden="true">
              <path d="M3 5H17M3 10H17M3 15H17" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
            </svg>
          </button>
          <FilterBar />
        </header>
        <main class="app-content">
          <router-view />
        </main>
      </div>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, watch, onMounted, onBeforeUnmount, computed } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'
import AppSidebar from './components/AppSidebar.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher,
    AppSidebar
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])
    const route = useRoute()

    // Mobile drawer state; closed automatically after any navigation
    const menuOpen = ref(false)
    watch(() => route.path, () => {
      menuOpen.value = false
    })

    // Sidebar mode. A saved user choice wins; otherwise the rail is the
    // default on tablet widths (769-1099px) and the full sidebar elsewhere.
    const STORAGE_KEY = 'sidebar-collapsed'
    const TABLET_QUERY = '(min-width: 769px) and (max-width: 1099px)'

    // localStorage can throw (privacy mode, blocked storage), so guard every access
    const readSavedCollapsed = () => {
      try {
        const saved = window.localStorage.getItem(STORAGE_KEY)
        if (saved === 'true') return true
        if (saved === 'false') return false
      } catch (err) {
        // ignore: fall back to the width-based default
      }
      return null
    }

    const savedCollapsed = ref(readSavedCollapsed())
    const tabletQuery = typeof window !== 'undefined' && window.matchMedia
      ? window.matchMedia(TABLET_QUERY)
      : null
    const isTablet = ref(tabletQuery ? tabletQuery.matches : false)
    const onTabletChange = (e) => {
      isTablet.value = e.matches
    }
    onMounted(() => {
      if (tabletQuery) tabletQuery.addEventListener('change', onTabletChange)
    })
    onBeforeUnmount(() => {
      if (tabletQuery) tabletQuery.removeEventListener('change', onTabletChange)
    })

    const sidebarCollapsed = computed(() =>
      savedCollapsed.value !== null ? savedCollapsed.value : isTablet.value
    )
    const sidebarWidth = computed(() =>
      sidebarCollapsed.value ? 'var(--sidebar-rail-width)' : 'var(--sidebar-width)'
    )
    const brandMark = computed(() => t('nav.companyName').charAt(0))

    const toggleSidebar = () => {
      savedCollapsed.value = !sidebarCollapsed.value
      try {
        window.localStorage.setItem(STORAGE_KEY, String(savedCollapsed.value))
      } catch (err) {
        // ignore: choice still applies for this session
      }
    }

    // Same six routes, in the same order, as the former top nav
    const navItems = computed(() => [
      { to: '/', label: t('nav.overview'), icon: 'dashboard' },
      { to: '/inventory', label: t('nav.inventory'), icon: 'inventory' },
      { to: '/orders', label: t('nav.orders'), icon: 'orders' },
      { to: '/spending', label: t('nav.finance'), icon: 'spending' },
      { to: '/demand', label: t('nav.demandForecast'), icon: 'demand' },
      { to: '/reports', label: t('nav.reports'), icon: 'reports' }
    ])

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    onMounted(loadTasks)

    return {
      t,
      menuOpen,
      navItems,
      sidebarCollapsed,
      sidebarWidth,
      brandMark,
      toggleSidebar,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
/* Base reset, body, shell layout (.app-shell, .app-header, .app-content) and .card come from styles/tokens.css */
/* Views rely on the zero-margin reset the old global styles provided */
* {
  margin: 0;
  padding: 0;
}

:root {
  --sidebar-rail-width: 64px;
}

.app {
  min-height: 100vh;
}

/* Column width follows --sidebar-current-width (set inline on .app-shell) and
   animates when the sidebar collapses or expands. Declared here so it overrides
   the fixed column in tokens.css. */
.app-shell {
  grid-template-columns: var(--sidebar-current-width, var(--sidebar-width)) minmax(0, 1fr);
  transition: grid-template-columns var(--transition);
}

/* Mobile: sidebar is an off-canvas drawer, content takes the full width */
@media (max-width: 768px) {
  .app-shell {
    grid-template-columns: minmax(0, 1fr);
  }
}

.menu-button {
  display: none;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  flex-shrink: 0;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  color: var(--color-text);
  cursor: pointer;
}

.menu-button:hover {
  background: var(--color-surface-muted);
}

/* Hamburger only below the mobile breakpoint, where the sidebar is a drawer */
@media (max-width: 768px) {
  .menu-button {
    display: inline-flex;
  }
  .app-header {
    padding: var(--space-2) var(--space-4);
  }
}

.page-header {
  margin-bottom: 1.5rem;
}

.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--color-text);
  margin-bottom: 0.375rem;
  letter-spacing: -0.025em;
}

.page-header p {
  color: var(--color-text-muted);
  font-size: 0.938rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
  margin-bottom: 1.5rem;
}

.stat-card {
  background: var(--color-surface);
  padding: 1.25rem;
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  transition: all 0.2s ease;
}

.stat-card:hover {
  border-color: #cbd5e1;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

.stat-label {
  color: var(--color-text-muted);
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.625rem;
}

.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value {
  color: #ea580c;
}

.stat-card.success .stat-value {
  color: #059669;
}

.stat-card.danger .stat-value {
  color: var(--color-danger);
}

.stat-card.info .stat-value {
  color: var(--color-accent);
}

.card {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: 1.25rem;
  border: 1px solid var(--color-border);
  margin-bottom: 1.25rem;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
  padding-bottom: 0.875rem;
  border-bottom: 1px solid var(--color-border);
}

.card-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.025em;
}

.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: var(--color-bg);
  border-top: 1px solid var(--color-border);
  border-bottom: 1px solid var(--color-border);
}

th {
  text-align: left;
  padding: 0.5rem 0.75rem;
  font-weight: 600;
  color: #475569;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: 0.5rem 0.75rem;
  border-top: 1px solid var(--color-surface-muted);
  color: #334155;
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: var(--color-bg);
}

.badge {
  display: inline-block;
  padding: 0.313rem 0.75rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success {
  background: #d1fae5;
  color: #065f46;
}

.badge.warning {
  background: #fed7aa;
  color: #92400e;
}

.badge.danger {
  background: #fecaca;
  color: #991b1b;
}

.badge.info {
  background: #dbeafe;
  color: #1e40af;
}

.badge.increasing {
  background: #d1fae5;
  color: #065f46;
}

.badge.decreasing {
  background: #fecaca;
  color: #991b1b;
}

.badge.stable {
  background: #e0e7ff;
  color: #3730a3;
}

.badge.high {
  background: #fecaca;
  color: #991b1b;
}

.badge.medium {
  background: #fed7aa;
  color: #92400e;
}

.badge.low {
  background: #dbeafe;
  color: #1e40af;
}

.loading {
  text-align: center;
  padding: 3rem;
  color: var(--color-text-muted);
  font-size: 0.938rem;
}

.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
  font-size: 0.938rem;
}
</style>
