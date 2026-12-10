<template>
  <div class="app">
    <AppSidebar
      v-model:collapsed="collapsed"
      v-model:open="drawerOpen"
      :items="navItems"
      :translate="t"
    >
      <template #brand="{ collapsed: iconsOnly }">
        <div class="logo" :class="{ 'is-collapsed': iconsOnly }">
          <template v-if="!iconsOnly">
            <h1>{{ t('nav.companyName') }}</h1>
            <span class="subtitle">{{ t('nav.subtitle') }}</span>
          </template>
          <!-- Icons-only width cannot fit the name: show the initial, keep full name accessible -->
          <span v-else class="logo-initial" :title="t('nav.companyName')">{{ t('nav.companyName').charAt(0) }}</span>
        </div>
      </template>

      <template #icon="{ item }">
        <svg width="20" height="20" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <template v-if="item.to === '/'">
            <rect x="3" y="3" width="6" height="6" rx="1" />
            <rect x="11" y="3" width="6" height="6" rx="1" />
            <rect x="3" y="11" width="6" height="6" rx="1" />
            <rect x="11" y="11" width="6" height="6" rx="1" />
          </template>
          <template v-else-if="item.to === '/inventory'">
            <path d="M3 6.5 10 3l7 3.5v7L10 17l-7-3.5z" />
            <path d="M3 6.5 10 10l7-3.5M10 10v7" />
          </template>
          <template v-else-if="item.to === '/orders'">
            <rect x="4" y="3" width="12" height="14" rx="1.5" />
            <path d="M7 7.5h6M7 10.5h6M7 13.5h3" />
          </template>
          <template v-else-if="item.to === '/spending'">
            <circle cx="10" cy="10" r="7" />
            <path d="M12.5 7.5c-.4-.8-1.3-1.2-2.5-1.2-1.4 0-2.4.7-2.4 1.7s.9 1.5 2.4 1.9c1.5.4 2.5.9 2.5 2s-1 1.8-2.5 1.8c-1.3 0-2.2-.5-2.6-1.3M10 5v1.3M10 13.7V15" />
          </template>
          <template v-else-if="item.to === '/demand'">
            <path d="M3 14.5 8 9.5l3 3 6-6" />
            <path d="M12 6.5h5v5" />
          </template>
          <template v-else-if="item.to === '/reports'">
            <path d="M5 3h7l3 3v11H5z" />
            <path d="M12 3v3h3M8 14v-3M10.5 14V9M13 14v-2" />
          </template>
          <circle v-else cx="10" cy="10" r="3" />
        </svg>
      </template>

      <template #footer="{ collapsed: iconsOnly }">
        <!-- sidebar-tools restyles the switcher/profile buttons and flips their dropdowns (see styles) -->
        <div class="sidebar-tools" :class="{ 'is-collapsed': iconsOnly }">
          <LanguageSwitcher />
          <ProfileMenu
            @show-profile-details="showProfileDetails = true"
            @show-tasks="showTasks = true"
          />
        </div>
      </template>
    </AppSidebar>

    <div class="main">
      <!-- One sticky region holds the mobile bar and the filters, so nothing needs a
           hard-coded top offset and the two never overlap. -->
      <div class="topbar">
        <div class="topbar-inner">
          <!-- Mobile-only: the sidebar is an off-canvas drawer below 768px -->
          <div class="mobile-bar">
            <button
              type="button"
              class="hamburger"
              :aria-label="t('nav.openMenu')"
              :aria-expanded="String(drawerOpen)"
              @click="drawerOpen = true"
            >
              <svg width="20" height="20" viewBox="0 0 20 20" aria-hidden="true">
                <path d="M3 5h14M3 10h14M3 15h14" stroke="currentColor" stroke-width="2" fill="none" />
              </svg>
            </button>
            <span class="mobile-title">{{ t('nav.companyName') }}</span>
          </div>
          <FilterBar />
        </div>
      </div>

      <main class="main-content">
        <router-view />
      </main>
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
import { ref, onMounted, computed, watch } from 'vue'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'
import AppSidebar from './components/AppSidebar.vue'

const STORAGE_KEY = 'sidebar-collapsed'

// true/false for a saved manual choice, null when none (or storage unavailable,
// e.g. private mode) so the sidebar falls back to its responsive default.
const readCollapsed = () => {
  try {
    const v = localStorage.getItem(STORAGE_KEY)
    return v === '1' ? true : v === '0' ? false : null
  } catch (e) {
    return null
  }
}
const writeCollapsed = (value) => {
  if (value === null) return
  try {
    localStorage.setItem(STORAGE_KEY, value ? '1' : '0')
  } catch (e) {
    // Persistence is optional
  }
}

const navItems = [
  { to: '/', labelKey: 'nav.overview' },
  { to: '/inventory', labelKey: 'nav.inventory' },
  { to: '/orders', labelKey: 'nav.orders' },
  { to: '/spending', labelKey: 'nav.finance' },
  { to: '/demand', labelKey: 'nav.demandForecast' },
  { to: '/reports', labelKey: 'nav.reports' }
]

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
    // null until the user toggles, so the sidebar keeps its responsive default
    const collapsed = ref(readCollapsed())
    const drawerOpen = ref(false)
    watch(collapsed, writeCollapsed)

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
      navItems,
      collapsed,
      drawerOpen,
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

<style scoped>
.app {
  display: grid;
  grid-template-columns: auto 1fr;
  min-height: 100vh;
}

/* min-width: 0 lets wide children (tables, charts) shrink instead of stretching the grid column */
.main {
  min-width: 0;
  display: flex;
  flex-direction: column;
}

/* Sticky at top:0 of the main column (no header above it any more). z-index stays
   below the sidebar so the sidebar's dropdowns and collapse toggle win overlaps. */
.topbar {
  position: sticky;
  top: 0;
  z-index: var(--z-topbar);
  padding: var(--space-3) var(--space-6);
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
}

.topbar-inner {
  max-width: var(--content-max-width);
  margin: 0 auto;
}

.main-content {
  flex: 1;
  width: 100%;
  max-width: var(--content-max-width);
  margin: 0 auto;
  padding: var(--space-6);
}

/* Brand */
.logo h1 {
  font-size: var(--font-size-lg);
  font-weight: 700;
  color: var(--color-text);
  letter-spacing: -0.025em;
  line-height: 1.2;
}

.subtitle {
  display: block;
  margin-top: var(--space-1);
  font-size: var(--font-size-xs);
  color: var(--color-text-muted);
}

.logo.is-collapsed {
  display: flex;
  justify-content: center;
}

.logo-initial {
  font-size: var(--font-size-lg);
  font-weight: 700;
  color: var(--color-accent);
}

/* Sidebar footer: LanguageSwitcher and ProfileMenu own their markup, so they are
   restyled from here through :deep rather than modified. */
.sidebar-tools {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
}

.sidebar-tools :deep(.language-button),
.sidebar-tools :deep(.profile-button) {
  width: 100%;
}

.sidebar-tools :deep(.chevron) {
  margin-left: auto;
}

/* The footer sits at the bottom-left of the viewport: the default dropdown (below,
   right-aligned) would fall off-screen and out to the left. Open upward from the
   left edge instead. The sidebar has no overflow clipping, so it may extend past it. */
.sidebar-tools :deep(.dropdown-menu) {
  top: auto;
  right: auto;
  bottom: calc(100% + var(--space-2));
  left: 0;
}

/* Icons-only: keep the buttons' accessible names (visually hidden, not display:none)
   and drop the chevron; shrink padding so the 32px avatar fits the narrow rail. */
.sidebar-tools.is-collapsed :deep(.profile-name),
.sidebar-tools.is-collapsed :deep(.language-label) {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
}

.sidebar-tools.is-collapsed :deep(.chevron) {
  display: none;
}

.sidebar-tools.is-collapsed :deep(.language-button),
.sidebar-tools.is-collapsed :deep(.profile-button) {
  justify-content: center;
  gap: 0;
  padding: var(--space-1);
}

.sidebar-tools.is-collapsed :deep(.language-button) {
  padding: var(--space-2);
}

/* Mobile bar */
.mobile-bar {
  display: none;
}

.hamburger {
  display: inline-flex;
  padding: var(--space-2);
  background: var(--color-surface);
  color: var(--color-text);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  cursor: pointer;
}

.hamburger:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

.mobile-title {
  font-weight: 700;
  color: var(--color-text);
}

@media (max-width: 767px) {
  /* The sidebar is position: fixed here, so one grid column is enough */
  .app {
    grid-template-columns: 1fr;
  }

  .topbar {
    padding: var(--space-2) var(--space-4);
  }

  .mobile-bar {
    display: flex;
    align-items: center;
    gap: var(--space-3);
    margin-bottom: var(--space-2);
  }

  .main-content {
    padding: var(--space-4);
  }
}
</style>
