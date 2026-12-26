# Frontend (`UI`)

Profile: service

A service without a frontend has nothing to grade here.

### UI-001 Build the frontend with plain Vue 3 and Vite, with components copied from govengers/ui

- **Severity:** must
- **Principle:** P2
- **Check:** `ui/package.json` lists a meta-framework on top of Vue (`nuxt`), another view framework (`react`, `svelte`, `@angular/core`), or a UI component library or CSS framework (`quasar`, `@nuxt/ui`, `vuetify`, `primevue`, `element-plus`, `tailwindcss`); [govengers/ui](https://github.com/govengers/ui) listed as a package dependency instead of copied; a component that govengers/ui ships, imported from a package or built again in the project.

The frontend is Vue 3 and TypeScript, built by Vite with Bun. Its components come from govengers/ui, which is not a package: copy the directory you need into the project and keep the header line that names the source commit. A copy is the project's own, so a local fix travels nowhere first and an upstream change breaks nothing. One component set also makes the products of the org look and behave the same.

Start from [INDEX.md](https://github.com/govengers/ui/blob/main/INDEX.md), which finds every piece by intent. What copied pieces need (`vue-router`, `vue-i18n`, `date-fns`, the generated livewire client) is not a UI library, and neither is a library for one job no piece covers.

An application already built on another framework or UI library waives this rule in `.govengers.yml` with that reason. A new application does not.

```jsonc
// bad: ui/package.json
"dependencies": {
  "nuxt": "4.0.0",
  "@nuxt/ui": "4.0.0"
}

// good: ui/package.json, with the components copied into ui/src
"dependencies": {
  "vue": "^3.5.0",
  "vue-router": "^5.0.0"
},
"devDependencies": {
  "@vitejs/plugin-vue": "^6.0.0",
  "vite": "^8.0.0"
}
```
