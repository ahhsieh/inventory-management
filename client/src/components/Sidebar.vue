<template>
  <aside class="sidebar" :class="{ collapsed: isCollapsed }">
    <div class="sidebar-header">
      <div class="logo" v-if="!isCollapsed">
        <h1>{{ t('nav.companyName') }}</h1>
        <span class="subtitle">{{ t('nav.subtitle') }}</span>
      </div>
      <div class="logo-mark" v-else>{{ logoInitial }}</div>
      <button
        class="collapse-toggle"
        type="button"
        @click="toggleCollapsed"
        :title="isCollapsed ? t('nav.expandSidebar') : t('nav.collapseSidebar')"
        :aria-label="isCollapsed ? t('nav.expandSidebar') : t('nav.collapseSidebar')"
      >
        <svg width="18" height="18" viewBox="0 0 18 18" fill="none" :class="{ flipped: isCollapsed }">
          <path d="M11 4L6 9L11 14" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
      </button>
    </div>

    <nav class="nav-list">
      <router-link
        v-for="item in navItems"
        :key="item.name"
        :to="item.path"
        class="nav-item"
        :class="{ active: isActive(item) }"
        :title="isCollapsed ? item.label : null"
      >
        <span class="nav-icon" v-html="item.icon"></span>
        <span class="nav-label" v-if="!isCollapsed">{{ item.label }}</span>
      </router-link>
    </nav>

    <div class="sidebar-footer">
      <LanguageSwitcher />
      <ProfileMenu
        @show-profile-details="$emit('show-profile-details')"
        @show-tasks="$emit('show-tasks')"
      />
    </div>
  </aside>
</template>

<script setup>
import { ref, computed } from 'vue'
import { useRoute } from 'vue-router'
import { useI18n } from '../composables/useI18n'
import LanguageSwitcher from './LanguageSwitcher.vue'
import ProfileMenu from './ProfileMenu.vue'

defineEmits(['show-profile-details', 'show-tasks'])

const route = useRoute()
const { t } = useI18n()

// Persist collapsed state across sessions
const STORAGE_KEY = 'sidebar-collapsed'
const isCollapsed = ref(localStorage.getItem(STORAGE_KEY) === 'true')

const toggleCollapsed = () => {
  isCollapsed.value = !isCollapsed.value
  localStorage.setItem(STORAGE_KEY, String(isCollapsed.value))
}

const logoInitial = computed(() => t('nav.companyName').charAt(0))

// Hand-rolled inline SVG icons, ~20px line-icon style (no icon library dependency)
const icons = {
  dashboard: `<svg width="20" height="20" viewBox="0 0 20 20" fill="none"><rect x="3" y="3" width="6" height="6" rx="1" stroke="currentColor" stroke-width="1.5"/><rect x="11" y="3" width="6" height="6" rx="1" stroke="currentColor" stroke-width="1.5"/><rect x="3" y="11" width="6" height="6" rx="1" stroke="currentColor" stroke-width="1.5"/><rect x="11" y="11" width="6" height="6" rx="1" stroke="currentColor" stroke-width="1.5"/></svg>`,
  inventory: `<svg width="20" height="20" viewBox="0 0 20 20" fill="none"><path d="M3 6L10 3L17 6V14L10 17L3 14V6Z" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/><path d="M3 6L10 9L17 6" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/><path d="M10 9V17" stroke="currentColor" stroke-width="1.5"/></svg>`,
  orders: `<svg width="20" height="20" viewBox="0 0 20 20" fill="none"><path d="M6 3H14C14.5523 3 15 3.44772 15 4V16C15 16.5523 14.5523 17 14 17H6C5.44772 17 5 16.5523 5 16V4C5 3.44772 5.44772 3 6 3Z" stroke="currentColor" stroke-width="1.5"/><path d="M8 2H12V4H8V2Z" stroke="currentColor" stroke-width="1.5"/><path d="M7.5 9H12.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M7.5 12H12.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>`,
  demand: `<svg width="20" height="20" viewBox="0 0 20 20" fill="none"><path d="M3 14L8 9L11 12L17 5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><path d="M12 5H17V10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></svg>`,
  spending: `<svg width="20" height="20" viewBox="0 0 20 20" fill="none"><circle cx="10" cy="10" r="7" stroke="currentColor" stroke-width="1.5"/><path d="M10 6V14" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M12.5 8C12.5 6.89543 11.3807 6 10 6C8.61929 6 7.5 6.89543 7.5 8C7.5 9.10457 8.61929 10 10 10C11.3807 10 12.5 10.8954 12.5 12C12.5 13.1046 11.3807 14 10 14C8.61929 14 7.5 13.1046 7.5 12" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>`,
  reports: `<svg width="20" height="20" viewBox="0 0 20 20" fill="none"><path d="M5 3H12L15 6V17H5V3Z" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/><path d="M12 3V6H15" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round"/><path d="M7.5 10H12.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/><path d="M7.5 13H12.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/></svg>`
}

// Route/label/icon map colocated here since it's only consumed by this component
const navItems = computed(() => [
  { name: 'dashboard', path: '/', label: t('nav.overview'), icon: icons.dashboard },
  { name: 'inventory', path: '/inventory', label: t('nav.inventory'), icon: icons.inventory },
  { name: 'orders', path: '/orders', label: t('nav.orders'), icon: icons.orders },
  { name: 'spending', path: '/spending', label: t('nav.finance'), icon: icons.spending },
  { name: 'demand', path: '/demand', label: t('nav.demandForecast'), icon: icons.demand },
  { name: 'reports', path: '/reports', label: t('nav.reports'), icon: icons.reports }
])

const isActive = (item) => route.path === item.path
</script>

<style scoped>
.sidebar {
  display: flex;
  flex-direction: column;
  width: var(--sidebar-width-expanded);
  min-width: var(--sidebar-width-expanded);
  height: 100vh;
  position: sticky;
  top: 0;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  transition: var(--sidebar-transition), min-width 0.2s ease;
  overflow: hidden;
}

.sidebar.collapsed {
  width: var(--sidebar-width-collapsed);
  min-width: var(--sidebar-width-collapsed);
}

.sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-2);
  padding: var(--space-5) var(--space-4);
  border-bottom: 1px solid var(--color-border);
  min-height: 70px;
}

.sidebar.collapsed .sidebar-header {
  padding: var(--space-5) var(--space-2);
  justify-content: center;
}

.logo {
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
  min-width: 0;
}

.logo h1 {
  font-size: 1.125rem;
  font-weight: 700;
  color: var(--color-text-primary);
  letter-spacing: -0.025em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.subtitle {
  font-size: 0.75rem;
  color: var(--color-text-secondary);
  font-weight: 400;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.logo-mark {
  width: 32px;
  height: 32px;
  border-radius: var(--radius-md);
  background: var(--color-accent);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 1rem;
  flex-shrink: 0;
}

.collapse-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  flex-shrink: 0;
  background: none;
  border: 1px solid var(--color-border);
  border-radius: var(--radius-sm);
  color: var(--color-text-secondary);
  cursor: pointer;
  transition: all 0.2s ease;
}

.collapse-toggle:hover {
  background: var(--color-bg);
  color: var(--color-text-primary);
  border-color: var(--color-border-strong);
}

.sidebar.collapsed .collapse-toggle {
  position: absolute;
  top: var(--space-2);
  right: var(--space-2);
}

.collapse-toggle svg {
  transition: transform 0.2s ease;
}

.collapse-toggle svg.flipped {
  transform: rotate(180deg);
}

.nav-list {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  padding: var(--space-4) var(--space-3);
  overflow-y: auto;
}

.sidebar.collapsed .nav-list {
  align-items: center;
  padding: var(--space-4) var(--space-2);
}

.nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-sm);
  color: var(--color-text-secondary);
  text-decoration: none;
  font-weight: 500;
  font-size: 0.938rem;
  transition: all 0.2s ease;
  white-space: nowrap;
}

.sidebar.collapsed .nav-item {
  width: 44px;
  justify-content: center;
  padding: var(--space-2);
}

.nav-item:hover {
  color: var(--color-text-primary);
  background: var(--color-bg);
}

.nav-item.active {
  color: var(--color-accent);
  background: var(--color-accent-subtle);
}

.nav-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.nav-label {
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-footer {
  display: flex;
  flex-direction: column;
  gap: var(--space-2);
  padding: var(--space-3);
  border-top: 1px solid var(--color-border);
}

.sidebar.collapsed .sidebar-footer {
  align-items: center;
}

.sidebar.collapsed .sidebar-footer :deep(.profile-name),
.sidebar.collapsed .sidebar-footer :deep(.language-label) {
  display: none;
}

.sidebar.collapsed .sidebar-footer :deep(.profile-button),
.sidebar.collapsed .sidebar-footer :deep(.language-button) {
  width: 44px;
  justify-content: center;
  padding: 0.5rem;
}

.sidebar.collapsed .sidebar-footer :deep(.dropdown-menu) {
  left: calc(100% + 0.5rem);
  top: 0;
  right: auto;
}
</style>
