<template>
  <!-- Overlay only matters on mobile, where the sidebar is a drawer -->
  <div v-if="open" class="sidebar-overlay" @click="$emit('close')"></div>

  <!-- sidebar-compact = icon-only rail; only takes effect at 769px and up (see CSS) -->
  <aside :class="['sidebar', { 'sidebar-open': open, 'sidebar-compact': collapsed }]">
    <div class="sidebar-brand">
      <div class="sidebar-brand-full">
        <slot name="brand"></slot>
      </div>
      <!-- Compact brand mark shown instead of the full brand in the rail -->
      <span class="sidebar-brand-mark" aria-hidden="true">{{ brandMark }}</span>
    </div>

    <nav class="sidebar-nav" aria-label="Main">
      <!-- Key by route path: unique and stable (never the array index) -->
      <router-link
        v-for="item in items"
        :key="item.to"
        :to="item.to"
        class="sidebar-link"
        :title="item.label"
        :aria-label="item.label"
        @click="$emit('close')"
      >
        <svg
          v-if="icons[item.icon]"
          class="sidebar-icon"
          width="20"
          height="20"
          viewBox="0 0 20 20"
          fill="none"
          aria-hidden="true"
        >
          <path
            :d="icons[item.icon]"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
            stroke-linejoin="round"
          />
        </svg>
        <span class="sidebar-label">{{ item.label }}</span>
      </router-link>
    </nav>

    <button
      class="sidebar-toggle"
      type="button"
      :aria-label="toggleLabel"
      :title="toggleLabel"
      :aria-expanded="!collapsed"
      @click="$emit('toggle')"
    >
      <svg
        class="sidebar-toggle-icon"
        width="20"
        height="20"
        viewBox="0 0 20 20"
        fill="none"
        aria-hidden="true"
      >
        <path d="M12 5L7 10L12 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </button>

    <div class="sidebar-footer">
      <slot name="footer"></slot>
    </div>
  </aside>
</template>

<script>
import { onMounted, onBeforeUnmount } from 'vue'

// 20x20 stroke icon paths, keyed by the `icon` field of each nav item
const icons = {
  dashboard: 'M3 3h6v6H3z M11 3h6v6h-6z M3 11h6v6H3z M11 11h6v6h-6z',
  inventory: 'M3 6l7-3 7 3v8l-7 3-7-3z M3 6l7 3 7-3 M10 9v8',
  orders: 'M6 3h8a1 1 0 011 1v13a1 1 0 01-1 1H6a1 1 0 01-1-1V4a1 1 0 011-1z M8 7h4 M8 10h4 M8 13h2',
  spending: 'M10 3a7 7 0 100 14 7 7 0 000-14z M10 6v8 M12 8c0-1-1-1.5-2-1.5S8 7 8 8s1 1.4 2 1.6 2 .6 2 1.6-1 1.5-2 1.5-2-.5-2-1.5',
  demand: 'M3 16l4-5 3 3 6-8 M12 6h4v4',
  reports: 'M4 17V9 M10 17V4 M16 17v-6'
}

export default {
  name: 'AppSidebar',
  props: {
    // [{ to: '/inventory', label: 'Inventory', icon: 'inventory' }, ...]
    items: { type: Array, required: true },
    // Drawer state on mobile; ignored on desktop where the sidebar is always visible
    open: { type: Boolean, default: false },
    // Icon-only rail (tablet/desktop only; the mobile drawer always shows labels)
    collapsed: { type: Boolean, default: false },
    // Single letter shown as the brand in the rail
    brandMark: { type: String, default: '' },
    // Translated aria-label/title for the collapse/expand toggle
    toggleLabel: { type: String, default: '' }
  },
  emits: ['close', 'toggle'],
  setup(props, { emit }) {
    // Escape closes the drawer (keyboard accessibility)
    const onKeydown = (e) => {
      if (e.key === 'Escape' && props.open) emit('close')
    }
    onMounted(() => window.addEventListener('keydown', onKeydown))
    onBeforeUnmount(() => window.removeEventListener('keydown', onKeydown))
    return { icons }
  }
}
</script>

<style scoped>
.sidebar {
  position: sticky;
  top: 0;
  z-index: 25; /* above sticky header so footer dropdowns are never covered */
  height: 100vh;
  display: flex;
  flex-direction: column;
  gap: var(--space-6);
  padding: var(--space-6) var(--space-4);
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  /* No overflow here: footer dropdowns open upward and must not be clipped */
}

.sidebar-brand {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.sidebar-brand h1 {
  margin: 0;
  font-size: var(--text-lg);
  font-weight: var(--weight-semibold);
  color: var(--color-text);
  letter-spacing: -0.02em;
}

.sidebar-brand .subtitle {
  font-size: var(--text-xs);
  color: var(--color-text-muted);
}

.sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  flex: 1;
  min-height: 0;
  overflow-y: auto; /* nav scrolls on short screens; sidebar itself does not clip */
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
  position: relative;
  display: flex;
  flex-direction: column;
  gap: var(--space-3);
  padding-top: var(--space-4);
  border-top: 1px solid var(--color-border);
}

.sidebar-overlay {
  display: none;
}

.sidebar-brand-mark {
  display: none;
}

.sidebar-link {
  display: flex;
  align-items: center;
  gap: var(--space-3);
}

.sidebar-icon {
  flex-shrink: 0;
}

.sidebar-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  align-self: flex-end;
  width: 32px;
  height: 32px;
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  color: var(--color-text-muted);
  cursor: pointer;
  transition: background var(--transition), color var(--transition);
}

.sidebar-toggle:hover {
  background: var(--color-surface-muted);
  color: var(--color-text);
}

.sidebar-toggle-icon {
  transition: transform var(--transition);
}

/* Compact rail: tablet and desktop only. The mobile drawer (max-width: 768px)
   never compacts, so every rule below sits behind min-width: 769px. */
@media (min-width: 769px) {
  .sidebar-compact {
    padding-left: var(--space-2);
    padding-right: var(--space-2);
  }
  .sidebar-compact .sidebar-brand-full,
  .sidebar-compact .sidebar-label {
    display: none;
  }
  .sidebar-compact .sidebar-brand-mark {
    display: flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    align-self: center;
    border-radius: var(--radius-md);
    background: var(--color-accent);
    color: var(--color-surface);
    font-weight: var(--weight-semibold);
    font-size: var(--text-lg);
  }
  .sidebar-compact .sidebar-link {
    justify-content: center;
    padding: var(--space-2);
  }
  .sidebar-compact .sidebar-toggle {
    align-self: center;
  }
  /* Chevron points right when collapsed (expand), left when expanded */
  .sidebar-compact .sidebar-toggle-icon {
    transform: rotate(180deg);
  }

  /* Footer controls (slot content from App.vue) reduced to icon/avatar only.
     The text is visually hidden, not display:none, to keep an accessible name. */
  .sidebar-compact .sidebar-footer :deep(.language-label),
  .sidebar-compact .sidebar-footer :deep(.profile-name) {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
    white-space: nowrap;
  }
  .sidebar-compact .sidebar-footer :deep(.chevron) {
    display: none;
  }
  .sidebar-compact .sidebar-footer :deep(.language-button),
  .sidebar-compact .sidebar-footer :deep(.profile-button) {
    justify-content: center;
    padding: var(--space-1);
    min-height: 40px;
  }
  /* Dropdowns open to the right of the rail, bottom-aligned with the trigger,
     so they stay inside the viewport; the aside has no overflow clipping. */
  .sidebar-compact .sidebar-footer :deep(.dropdown-menu) {
    left: calc(100% + var(--space-2));
    bottom: 0;
    min-width: 224px;
  }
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
  }
  .sidebar.sidebar-open {
    transform: translateX(0);
    /* Shadow only when open: while translated off-screen it would bleed onto the left edge */
    box-shadow: var(--shadow-lg);
  }
  .sidebar-toggle {
    display: none;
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
