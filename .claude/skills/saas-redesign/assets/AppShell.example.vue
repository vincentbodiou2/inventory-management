<!--
  Example root layout (reference, adapt to the target app).
  NOTE: no global styles here. tokens.css must be imported ONCE in main.js
  (import './tokens.css'); this file only consumes its CSS variables.
-->
<script>
import { ref, watch } from 'vue'
import AppSidebar from './AppSidebar.vue'

const STORAGE_KEY = 'sidebar-collapsed'

// Returns true/false for a saved manual choice, null when none (or storage
// is unavailable, e.g. private mode) so the responsive default applies.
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
    // Persistence is optional; ignore
  }
}

export default {
  name: 'AppShell',
  components: { AppSidebar },
  setup() {
    // Placeholder routes: replace with the app's real ones
    const items = [
      { to: '/', labelKey: 'nav.dashboard', group: 'nav.overview' },
      { to: '/items', labelKey: 'nav.items', group: 'nav.manage' },
      { to: '/orders', labelKey: 'nav.orders', group: 'nav.manage' },
      { to: '/reports', labelKey: 'nav.reports', group: 'nav.insights' }
    ]

    // null until the user toggles: lets the sidebar pick wide/medium default
    const collapsed = ref(readCollapsed())
    const drawerOpen = ref(false)

    watch(collapsed, writeCollapsed)

    // With i18n, pass e.g. (key) => t(key); omit the prop otherwise
    const translate = (key) => key

    return { items, collapsed, drawerOpen, translate }
  }
}
</script>

<template>
  <div class="app-shell">
    <AppSidebar
      v-model:collapsed="collapsed"
      v-model:open="drawerOpen"
      :items="items"
      :translate="translate"
    >
      <template #brand>
        <strong>App name</strong>
      </template>
      <!-- Optional: <template #icon="{ item }"> render the app's icon for item.to </template> -->
      <template #footer="{ collapsed: iconsOnly }">
        <!-- Shrink profile / language switcher when icons-only -->
        <small v-if="!iconsOnly">Profile / language switcher</small>
        <small v-else>P</small>
      </template>
    </AppSidebar>

    <div class="main">
      <!-- Mobile-only bar: the sidebar is off-canvas below 768px -->
      <div class="mobile-bar">
        <button
          type="button"
          class="hamburger"
          aria-label="Open navigation"
          :aria-expanded="String(drawerOpen)"
          @click="drawerOpen = true"
        >
          <svg width="20" height="20" viewBox="0 0 20 20" aria-hidden="true">
            <path d="M3 5h14M3 10h14M3 15h14" stroke="currentColor" stroke-width="2" fill="none" />
          </svg>
        </button>
      </div>

      <!-- Sticky at top:0 of the main column, so no offset depends on a header -->
      <header class="topbar">
        <slot name="topbar"></slot>
      </header>

      <main class="content">
        <router-view />
      </main>
    </div>
  </div>
</template>

<style scoped>
.app-shell {
  display: grid;
  grid-template-columns: auto 1fr;
  min-height: 100vh;
  background: var(--color-bg);
  color: var(--color-text);
}

/* min-width: 0 lets wide children (tables, charts) shrink instead of overflowing the grid */
.main { min-width: 0; display: flex; flex-direction: column; }

.topbar {
  position: sticky;
  top: 0;
  z-index: var(--z-sidebar);
  padding: var(--space-3) var(--space-6);
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
}
.topbar:empty { display: none; }

.content {
  width: 100%;
  max-width: var(--content-max-width);
  margin: 0 auto;
  padding: var(--space-6);
  box-sizing: border-box;
}

.mobile-bar { display: none; }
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

@media (max-width: 767px) {
  /* Sidebar is position: fixed on mobile, so a single column is enough */
  .app-shell { grid-template-columns: 1fr; }
  .mobile-bar {
    display: flex;
    padding: var(--space-2) var(--space-4);
    background: var(--color-surface);
    border-bottom: 1px solid var(--color-border);
  }
  .topbar { padding: var(--space-3) var(--space-4); }
  .content { padding: var(--space-4); }
}
</style>
