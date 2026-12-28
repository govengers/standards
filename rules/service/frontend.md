# Frontend (`UI`)

Profile: service

A service without a frontend has nothing to grade here.

### UI-001 Build the frontend with plain Vue 3 and Vite, with components copied from govengers/ui

- **Severity:** must
- **Principle:** P2
- **Check:** `ui/package.json` lists a meta-framework on top of Vue (`nuxt`), another view framework (`react`, `svelte`, `@angular/core`), or a UI component library or CSS framework (`quasar`, `@nuxt/ui`, `vuetify`, `primevue`, `element-plus`, `tailwindcss`); [govengers/ui](https://github.com/govengers/ui) listed as a package dependency instead of copied; a component that govengers/ui ships, imported from a package or built again in the project.

The frontend is Vue 3 and TypeScript, built by Vite with Bun. Its components come from govengers/ui, which is not a package: copy the directory you need into the project and keep the header line that names the source commit. A copy is the project's own, so a local fix travels nowhere first and an upstream change breaks nothing. One component set also makes the products of the org look and behave the same.

A new frontend starts with the copy command, `node copy.mjs start <look>` from [govengers.github.io/ui](https://govengers.github.io/ui/), and gets every further piece and page the same way; an agent reads [llms.txt](https://govengers.github.io/ui/llms.txt) first. [INDEX.md](https://github.com/govengers/ui/blob/main/INDEX.md) finds a piece by intent. What copied pieces need (`vue-router`, `vue-i18n`, `date-fns`, the generated livewire client) is not a UI library, and neither is a library for one job no piece covers.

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

### UI-002 Take every decision about the interface from govengers/ui

- **Severity:** must
- **Principle:** P2, P8
- **Check:** a frontend without the design contract `DESIGN.md` that names its look, or a page that breaks it without a line under its exceptions; a colour, length, font or duration written as a literal in a `.vue` or `.css` file instead of `var(--ui-*)`; CI that does not run the project's `ui-lint`; a repo document that states its own rules for forms, tables, dialogs, empty states, motion or accessibility where govengers/ui has a pattern or a card for it; a component built in the project for a job the index of govengers/ui covers.

[govengers/ui](https://govengers.github.io/ui/) is the source of truth for the interface: which look a product wears, how a list page, a form or a dialog behaves, what moves and for how long, how a page stays usable with a keyboard and a finger. These standards do not repeat any of it, so there is nothing here to go stale. Read it there: the looks, the patterns, the card of a piece, and the sample applications, which show the patterns at work on whole screens.

A product decides three things of its own, and writes them into `DESIGN.md`: its look (one of the shipped ones, or one derived from its brand), its page recipes, and its exceptions with their reason. A gap in a piece is fixed in the copy and offered to govengers/ui, so the next product does not meet it again.

The reviewer runs the copy's own gate and judges pages with the review workbook of govengers/ui, `workbooks/review-ui/`, which looks at pictures before code.

```vue
<!-- bad: a look of its own, invisible to the look, the dark theme and the linter -->
<button class="save">Save</button>
<style scoped>
.save { background: #2563eb; padding: 10px 14px; transition: all 0.3s; }
</style>

<!-- good: the piece, which carries states, focus, motion and both themes -->
<Button variant="primary" type="submit" :loading="saving" data-action="saveInvoice">Save invoice</Button>
```
