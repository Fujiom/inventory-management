<!--
  Reference sidebar for the SaaS redesign. Adapt, don't copy blindly:
  - Pass `items` built from the app's existing router routes.
  - Put the brand in the `brand` slot, language/profile controls in `footer`.
  - Requires tokens.css and vue-router. Written in the Composition API
    setup() style used by this project's components.

  Usage in App.vue:
    <div class="app-shell">
      <AppSidebar :items="navItems" :open="menuOpen" @close="menuOpen = false">
        <template #brand><h1>{{ t('nav.companyName') }}</h1></template>
        <template #footer><LanguageSwitcher /><ProfileMenu /></template>
      </AppSidebar>
      <div class="app-main">
        <header class="app-header">
          <button class="menu-button" aria-label="Open menu" @click="menuOpen = true">Menu</button>
          ...
        </header>
        <main class="app-content"><router-view /></main>
      </div>
    </div>
-->
<template>
  <!-- Overlay only matters on mobile, where the sidebar is a drawer -->
  <div v-if="open" class="sidebar-overlay" @click="$emit('close')"></div>

  <aside :class="['sidebar', { 'sidebar-open': open }]">
    <div class="sidebar-brand">
      <slot name="brand"></slot>
    </div>

    <nav class="sidebar-nav" aria-label="Main">
      <!-- Key by route path: unique and stable (never the array index) -->
      <router-link
        v-for="item in items"
        :key="item.to"
        :to="item.to"
        class="sidebar-link"
        @click="$emit('close')"
      >
        {{ item.label }}
      </router-link>
    </nav>

    <div class="sidebar-footer">
      <slot name="footer"></slot>
    </div>
  </aside>
</template>

<script>
import { onMounted, onBeforeUnmount } from 'vue'

export default {
  name: 'AppSidebar',
  props: {
    // [{ to: '/inventory', label: 'Inventory' }, ...]
    items: { type: Array, required: true },
    // Drawer state on mobile; ignored on desktop where the sidebar is always visible
    open: { type: Boolean, default: false }
  },
  emits: ['close'],
  setup(props, { emit }) {
    // Escape closes the drawer (keyboard accessibility)
    const onKeydown = (e) => {
      if (e.key === 'Escape' && props.open) emit('close')
    }
    onMounted(() => window.addEventListener('keydown', onKeydown))
    onBeforeUnmount(() => window.removeEventListener('keydown', onKeydown))
    return {}
  }
}
</script>

<style scoped>
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
  gap: var(--space-6);
  padding: var(--space-6) var(--space-4);
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  overflow-y: auto;
}

.sidebar-brand h1 {
  margin: 0;
  font-size: var(--text-lg);
  font-weight: var(--weight-semibold);
  color: var(--color-text);
  letter-spacing: -0.02em;
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  flex: 1;
}

.sidebar-link {
  display: block;
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-text-muted);
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  text-decoration: none;
  transition: background var(--transition), color var(--transition);
}

.sidebar-link:hover {
  background: var(--color-surface-muted);
  color: var(--color-text);
}

/* router-link adds this class to the link of the current route */
.sidebar-link.router-link-exact-active {
  background: var(--color-accent-soft);
  color: var(--color-accent-strong);
}

.sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
  padding-top: var(--space-4);
  border-top: 1px solid var(--color-border);
}

.sidebar-overlay {
  display: none;
}

/* Mobile: sidebar becomes an off-canvas drawer */
@media (max-width: 768px) {
  .sidebar {
    position: fixed;
    inset: 0 auto 0 0;
    z-index: 40;
    width: var(--sidebar-width);
    transform: translateX(-100%);
    transition: transform var(--transition);
    box-shadow: var(--shadow-lg);
  }
  .sidebar.sidebar-open {
    transform: translateX(0);
  }
  .sidebar-overlay {
    display: block;
    position: fixed;
    inset: 0;
    z-index: 30;
    background: rgba(15, 23, 42, 0.4);
  }
}
</style>
