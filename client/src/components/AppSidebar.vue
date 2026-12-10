<!--
  Left sidebar navigation.
  Relies on CSS variables from styles/tokens.css (imported once in main.js).
  States: wide (> 1024px) expanded, medium (768-1024px) icons-only,
  narrow (< 768px) off-canvas drawer.
-->
<script>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

// Keep in sync with the media queries in <style>
const MEDIUM_QUERY = '(max-width: 1024px)'
const NARROW_QUERY = '(max-width: 767px)'

export default {
  name: 'AppSidebar',
  props: {
    // [{ to, labelKey, icon?, group? }]
    items: { type: Array, default: () => [] },
    // Identity by default so apps without i18n still render the key
    translate: { type: Function, default: (key) => key },
    // null = follow the responsive default; true/false = manual user choice
    collapsed: { type: Boolean, default: null },
    // Mobile drawer state (< 768px)
    open: { type: Boolean, default: false },
    navLabel: { type: String, default: 'Main navigation' }
  },
  emits: ['update:collapsed', 'update:open'],
  setup(props, { emit }) {
    const isMedium = ref(false)
    const isNarrow = ref(false)
    const lists = []

    // Manual choice overrides the responsive default: otherwise resizing the
    // window would silently undo what the user explicitly picked.
    const effectiveCollapsed = computed(() =>
      props.collapsed === null ? isMedium.value : props.collapsed
    )
    // The drawer is always full width, so icons-only never applies there
    const iconsOnly = computed(() => effectiveCollapsed.value && !isNarrow.value)

    const groups = computed(() => {
      const map = new Map()
      for (const item of props.items) {
        const key = item.group || ''
        if (!map.has(key)) map.set(key, [])
        map.get(key).push(item)
      }
      return Array.from(map, ([name, items]) => ({ name, items }))
    })

    // Emitting an explicit boolean turns the choice into a manual one
    const toggleCollapsed = () => emit('update:collapsed', !effectiveCollapsed.value)
    const closeDrawer = () => emit('update:open', false)

    const onKeydown = (e) => {
      if (e.key === 'Escape' && props.open) closeDrawer()
    }

    // Subscribe to a media query and mirror it into a ref
    const watchQuery = (query, target) => {
      if (typeof window === 'undefined' || !window.matchMedia) return
      const mql = window.matchMedia(query)
      const update = () => { target.value = mql.matches }
      update()
      mql.addEventListener('change', update)
      lists.push({ mql, update })
    }

    onMounted(() => {
      watchQuery(MEDIUM_QUERY, isMedium)
      watchQuery(NARROW_QUERY, isNarrow)
      document.addEventListener('keydown', onKeydown)
    })
    onBeforeUnmount(() => {
      lists.forEach(({ mql, update }) => mql.removeEventListener('change', update))
      document.removeEventListener('keydown', onKeydown)
    })

    return { groups, iconsOnly, toggleCollapsed, closeDrawer }
  }
}
</script>

<template>
  <div>
    <div v-if="open" class="sidebar-backdrop" @click="closeDrawer"></div>

    <aside class="sidebar" :class="{ 'is-collapsed': iconsOnly, 'is-open': open }">
      <div class="sidebar-brand">
        <slot name="brand" :collapsed="iconsOnly"></slot>
      </div>

      <nav :aria-label="navLabel" class="sidebar-nav">
        <section v-for="group in groups" :key="group.name || '__ungrouped'" class="nav-group">
          <h2 v-if="group.name" class="group-heading">{{ translate(group.name) }}</h2>
          <ul class="nav-list">
            <li v-for="item in group.items" :key="item.to">
              <router-link
                :to="item.to"
                class="nav-link"
                active-class="is-active"
                :title="iconsOnly ? translate(item.labelKey) : undefined"
                @click="closeDrawer"
              >
                <span class="nav-icon" aria-hidden="true">
                  <slot name="icon" :item="item">
                    <svg width="16" height="16" viewBox="0 0 16 16">
                      <circle cx="8" cy="8" r="3" fill="currentColor" />
                    </svg>
                  </slot>
                </span>
                <span class="nav-label">{{ translate(item.labelKey) }}</span>
              </router-link>
            </li>
          </ul>
        </section>
      </nav>

      <div class="sidebar-footer">
        <slot name="footer" :collapsed="iconsOnly"></slot>
      </div>

      <button
        type="button"
        class="collapse-toggle"
        :aria-label="iconsOnly ? 'Expand sidebar' : 'Collapse sidebar'"
        :aria-expanded="String(!iconsOnly)"
        @click="toggleCollapsed"
      >
        <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true" :class="{ flipped: iconsOnly }">
          <path d="M10 3 5 8l5 5" fill="none" stroke="currentColor" stroke-width="2" />
        </svg>
      </button>
    </aside>
  </div>
</template>

<style scoped>
/* Sticky + 100vh keeps the sidebar pinned while only the main column scrolls.
   z-index sits above the top bar (--z-topbar) so the collapse toggle, which
   overhangs the sidebar edge, and footer dropdowns are never covered by it. */
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  width: var(--sidebar-width);
  display: flex;
  flex-direction: column;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  z-index: var(--z-sidebar);
  transition: width var(--transition-fast);
}
.sidebar.is-collapsed { width: var(--sidebar-width-collapsed); }

.sidebar-brand { padding: var(--space-4); min-height: var(--space-8); }
.sidebar-nav { flex: 1; overflow-y: auto; padding: var(--space-2); }
.nav-group + .nav-group { margin-top: var(--space-4); }

.group-heading {
  margin: 0 0 var(--space-1);
  padding: 0 var(--space-3);
  font-size: var(--font-size-xs);
  font-weight: 600;
  text-transform: uppercase;
  color: var(--color-text-muted);
}
.nav-list { list-style: none; margin: 0; padding: 0; }

.nav-link {
  position: relative;
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-text);
  font-size: var(--font-size-sm);
  text-decoration: none;
}
.nav-link:hover { background: var(--color-bg); }
.nav-link.is-active {
  color: var(--color-accent);
  background: var(--color-accent-soft);
}
/* Pseudo-element so the 3px indicator does not shift content */
.nav-link.is-active::before {
  content: '';
  position: absolute;
  left: 0;
  top: var(--space-1);
  bottom: var(--space-1);
  width: 3px;
  border-radius: var(--radius-sm);
  background: var(--color-accent);
}
.nav-icon { display: inline-flex; flex-shrink: 0; }

.sidebar-footer { padding: var(--space-3); border-top: 1px solid var(--color-border); }

.collapse-toggle {
  position: absolute;
  top: var(--space-4);
  right: calc(var(--space-3) * -1);
  display: inline-flex;
  padding: var(--space-1);
  background: var(--color-surface);
  color: var(--color-text-muted);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  box-shadow: var(--shadow-sm);
  cursor: pointer;
}
.collapse-toggle svg { transition: transform var(--transition-fast); }
.collapse-toggle svg.flipped { transform: rotate(180deg); }

.nav-link:focus-visible,
.collapse-toggle:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

/* Icons-only: visually hidden but NOT display:none, so the accessible name survives */
.sidebar.is-collapsed .nav-label,
.sidebar.is-collapsed .group-heading {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
.sidebar.is-collapsed .nav-link { justify-content: center; }
/* Group headings collapse to a thin divider between groups */
.sidebar.is-collapsed .nav-group + .nav-group {
  margin-top: var(--space-2);
  padding-top: var(--space-2);
  border-top: 1px solid var(--color-border);
}

.sidebar-backdrop { display: none; }

/* Below 768px the sidebar leaves the grid flow and becomes an off-canvas drawer:
   fixed + translateX keeps it out of layout, and --z-overlay puts it above the
   sticky top bar. The same selector is repeated for .is-collapsed because a manual
   "collapsed" choice must not shrink the drawer. */
@media (max-width: 767px) {
  .sidebar,
  .sidebar.is-collapsed {
    position: fixed;
    inset: 0 auto 0 0;
    width: var(--sidebar-width);
    transform: translateX(-100%);
    transition: transform var(--transition-fast);
    box-shadow: var(--shadow-md);
    z-index: var(--z-overlay);
  }
  .sidebar.is-open { transform: translateX(0); }
  .collapse-toggle { display: none; }
  .sidebar-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    background: var(--color-text);
    opacity: 0.4;
    /* Just under the drawer, above page content */
    z-index: calc(var(--z-overlay) - 1);
  }
}
</style>
