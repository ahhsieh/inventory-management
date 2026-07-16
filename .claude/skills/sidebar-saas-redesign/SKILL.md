---
name: sidebar-saas-redesign
description: Redesigns a Vue 3 application's UI shell into a modern SaaS-style interface with a collapsible left sidebar (replacing a top nav bar), a CSS custom-property design-token system, and consistent spacing/radius/shadow. Use this skill when asked to redesign the UI into a sidebar layout, convert a top nav to a sidebar, make the app "look like a modern SaaS product", or introduce design tokens across a Vue app.
---

# Sidebar SaaS Redesign

A repeatable methodology for converting a Vue 3 app's top-nav shell into a collapsible left-sidebar layout with a real design-token system. This skill is **discovery-driven and portable** — it must work on whatever Vue 3 app it's run against, so every phase starts by finding the relevant files rather than assuming fixed paths.

## Non-Negotiable Constraints

- **Discover, don't assume.** Never hardcode a file path in your reasoning just because a past run used it. Use Glob/Grep at the start of each phase to (re)find the router config, the shell component, the views directory, and existing global styles.
- **Delegate all `.vue` work.** Any creation or non-trivial modification of a `.vue` file must go through the project's frontend subagent (in this repo, `vue-expert`; check the project's `CLAUDE.md` for the equivalent if different). This applies to Phases 2–4. Phase 0 (discovery) and Phase 5 (verification) are read-only/browser-driven and are **not** delegated.

## Phase 0 — Discovery & Inventory

Read-only. Build a summary that every later phase depends on:

1. **Router & shell.** Find the app's router config (`createRouter` / routes array) and the root shell/layout component — the one rendering a persistent nav plus `<router-view>`. Grep for `<router-view` if it isn't obvious from the entry file.
2. **Views vs. routes.** List the views/pages directory and cross-reference against the route table. Flag any view file that isn't wired to a route — an **orphan**. Don't silently redesign or silently drop these; surface them and ask the user whether to route them in, leave them alone, or delete them.
3. **Existing global styles.** Check whether shared styles live in the shell component's unscoped `<style>` block or in a standalone stylesheet. Note any per-view style drift (a view redefining shared classes like `.card`/`.badge` with different values) — this is what the token system in Phase 1 will fix.
4. **Route metadata.** Check each route for `name` / `meta.label` / `meta.icon`. Record what exists vs. what Phase 3 will need to add.
5. **Nav-adjacent components.** Find components currently rendered inside the top nav besides plain nav links — profile/user menu, language switcher, notifications, search, etc. These need a new home in or near the sidebar.
6. **Layout-coupling gotchas.** Grep for `position: sticky` / `position: fixed` combined with a `top:` value — check whether it numerically matches the current nav bar's height. These break once the top nav disappears and must be fixed in Phase 4.
7. **i18n coverage.** If the app has a translation layer (a `useI18n`-style composable, a `locales/` directory), note where nav labels come from and flag any nav strings that are inconsistently translated (some hardcoded, some translated).

**Deliverable:** a discovery summary (shell component path, router path, views directory, route-metadata gaps, existing/absent global stylesheet, nav-adjacent components to relocate, orphaned views, layout-coupling gotchas, i18n gaps). Nothing in Phases 1–4 should start without this in hand.

## Phase 1 — Design Token System

1. From the discovery summary, sample the current palette/spacing/radius/shadow actually used in the shell and 2–3 representative views — enough to derive tokens that match the app's existing intent (its accent color, its neutral tone), not a generic palette pasted blindly.
2. Decide the insertion point: a standalone global stylesheet if one exists, otherwise a `:root { ... }` block added to the shell component's unscoped `<style>` (most Vue apps this size have no separate global CSS file).
3. Emit the token block using the starter set below as a shape — adapt hue values to what discovery found.
4. Do **not** attempt an app-wide find/replace of every hardcoded value in this phase. That's Phase 4's job, scoped to the files actually touched, so the diff stays reviewable.

## Phase 2 — Sidebar Component Construction

Delegate to the frontend subagent: create a new sidebar component (e.g. `Sidebar.vue`) in the project's components directory, using the skeleton below as a starting structure:

- Collapsible: fixed width expanded (~240px), icon-only collapsed (~64px), a toggle control.
- Collapse state persisted — via `localStorage` **unless** discovery found an existing app-wide settings/store mechanism, in which case prefer that over introducing a second persistence path.
- Nav items generated from route metadata (icon + label + active-state), not hardcoded per item.
- `brand`/`footer` slots so the logo and profile menu are supplied by the call site, keeping the component app-agnostic.
- Icons: check `package.json` for an existing icon library before introducing a new dependency; fall back to small inline SVGs if none exists.

## Phase 3 — Shell Integration & Route Metadata

1. If route metadata is missing, delegate adding `meta: { label, icon }` per route — derive labels from existing nav text/i18n keys found in Phase 0 rather than inventing new copy. Propose the icon-to-route mapping to the user before committing it (this is inherently a judgment call).
2. Resolve orphaned views per the user's Phase 0 answer before generating nav items from them.
3. Delegate replacing the shell's top-nav markup with the new sidebar component, restructuring the root layout from a vertical stack to a horizontal flex/grid (sidebar column + content column), and relocating the nav-adjacent components identified in Phase 0 into the sidebar's footer area (or a slim top bar retained for page-level controls, if the app has one — confirm this placement decision with the user if it's ambiguous).
4. Tell the subagent explicitly to preserve existing modal components and root-level app state — only nav/header markup and the layout wrapper change.

## Phase 4 — Content Migration & Cleanup

1. Delegate fixing every layout-coupling gotcha from Phase 0 — a sticky/fixed offset sized to the old nav's height should generally be removed or reworked, since a left sidebar doesn't consume vertical space at the top of the content column.
2. Delegate adopting Phase 1's tokens in the shell, sidebar, and shared card/table/badge classes first. Only extend retokenization into individual views if style drift there is widespread — confirm with the user before a full sweep rather than assuming it's wanted.
3. Delegate deleting dead CSS selectors left behind for the removed top-nav markup.
4. **Out of scope:** architectural rewrites (e.g. Options API → Composition API, ad-hoc HTTP calls → a centralized API client) on views merely touched during this pass. Flag such divergence as a finding for the user, don't silently "fix" it — that's unrelated scope creep that risks bugs outside the redesign.

## Phase 5 — Verification

Not delegated — done directly, browser-driven:

1. Start the dev server (check for an existing project skill/command to do this first; otherwise use `package.json` scripts).
2. Using the browser: confirm the sidebar renders correctly expanded and collapsed; toggle it and confirm the content area reflows (not an overlay) and the collapse state survives a reload; click every nav item and confirm correct routing plus active-state highlighting; confirm relocated components (profile menu, language switcher, etc.) still work; check for new console errors; check a couple of narrower viewport widths for breakage.
3. Re-check that every layout-coupling gotcha from Phase 0 is visually fixed, and grep once more for dead top-nav selectors to confirm Phase 4's cleanup was complete.
4. Report back: what was verified, any views not yet retokenized, and any open judgment calls from below still needing a decision.

## Reference: CSS Custom Properties Starter Set

Adapt hues to what Phase 0 discovery found — this is a shape to fill in, not a fixed brand.

```css
:root {
  /* Neutrals */
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-text-primary: #0f172a;
  --color-text-secondary: #475569;
  --color-text-muted: #64748b;

  /* Accent — replace with the app's existing brand/accent color */
  --color-accent: #2563eb;
  --color-accent-subtle: #eff6ff;
  --color-accent-hover: #1d4ed8;

  /* Semantic status */
  --color-success: #059669;
  --color-success-subtle: #d1fae5;
  --color-warning: #ea580c;
  --color-warning-subtle: #fed7aa;
  --color-danger: #dc2626;
  --color-danger-subtle: #fecaca;
  --color-info: #2563eb;
  --color-info-subtle: #dbeafe;

  /* Spacing (4px base) */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;

  /* Radius */
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 14px;
  --radius-pill: 9999px;

  /* Shadow */
  --shadow-sm: 0 1px 3px 0 rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.06);
  --shadow-lg: 0 10px 25px rgba(0, 0, 0, 0.08);

  /* Sidebar dimensions */
  --sidebar-width-expanded: 240px;
  --sidebar-width-collapsed: 64px;
  --sidebar-transition: width 0.2s ease;
}
```

## Reference: Sidebar Component Skeleton

A shape to adapt, not a drop-in file — the call site builds `navItems` from route `meta` and supplies `brand`/`footer` slot content.

```vue
<script setup>
import { ref, watch } from 'vue'
import { useRoute } from 'vue-router'

const props = defineProps({
  navItems: { type: Array, required: true }, // [{ path, label, icon }]
  storageKey: { type: String, default: 'sidebar-collapsed' }
})

const route = useRoute()
const collapsed = ref(localStorage.getItem(props.storageKey) === 'true')

watch(collapsed, (value) => {
  localStorage.setItem(props.storageKey, String(value))
})

const toggleCollapsed = () => { collapsed.value = !collapsed.value }
const isActive = (item) =>
  item.path === '/' ? route.path === '/' : route.path.startsWith(item.path)
</script>

<template>
  <aside class="sidebar" :class="{ 'sidebar--collapsed': collapsed }">
    <div class="sidebar-brand">
      <slot name="brand" />
      <span v-if="!collapsed" class="sidebar-brand-text"><slot name="brand-text" /></span>
    </div>

    <nav class="sidebar-nav">
      <router-link
        v-for="item in navItems"
        :key="item.path"
        :to="item.path"
        class="sidebar-nav-item"
        :class="{ 'sidebar-nav-item--active': isActive(item) }"
      >
        <span class="sidebar-nav-icon" v-html="item.icon" />
        <span v-if="!collapsed" class="sidebar-nav-label">{{ item.label }}</span>
      </router-link>
    </nav>

    <button
      class="sidebar-toggle"
      type="button"
      :aria-label="collapsed ? 'Expand sidebar' : 'Collapse sidebar'"
      @click="toggleCollapsed"
    >
      <span class="sidebar-toggle-icon" :class="{ 'sidebar-toggle-icon--flipped': collapsed }" />
    </button>

    <div class="sidebar-footer">
      <slot name="footer" />
    </div>
  </aside>
</template>

<style scoped>
.sidebar {
  display: flex;
  flex-direction: column;
  width: var(--sidebar-width-expanded);
  transition: var(--sidebar-transition);
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
  height: 100vh;
  position: sticky;
  top: 0;
  flex-shrink: 0;
}
.sidebar--collapsed { width: var(--sidebar-width-collapsed); }
.sidebar-brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-4);
  border-bottom: 1px solid var(--color-border);
}
.sidebar-nav {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  padding: var(--space-3);
  flex: 1;
  overflow-y: auto;
}
.sidebar-nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-sm);
  color: var(--color-text-muted);
  text-decoration: none;
  font-weight: 500;
}
.sidebar-nav-item:hover { background: var(--color-bg); color: var(--color-text-primary); }
.sidebar-nav-item--active { background: var(--color-accent-subtle); color: var(--color-accent); }
.sidebar-footer { border-top: 1px solid var(--color-border); padding: var(--space-3); }
</style>
```

## Open Judgment Calls

Document these explicitly to future users rather than silently picking an answer:

- **Retokenization scope:** shell + shared classes always; per-view retokenization only if drift is widespread, confirmed with the user first.
- **Architecture boundary:** never fold in Options→Composition API or API-client migrations as part of this redesign — flag, don't fix.
- **Icon sourcing:** prefer no new dependency; check `package.json` before adding an icon library.
- **Route-metadata authoring:** icon/label mapping is a proposal, not a silent commit — confirm with the user.
- **Collapse persistence:** prefer an existing app-wide settings mechanism over introducing `localStorage` if one already exists.
- **i18n gaps:** surface inconsistent nav-label translation coverage as a finding; don't assume whether fixing it is in scope.
