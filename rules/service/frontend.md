# Frontend (`UI`)

Profile: service

A service without a frontend has nothing to grade here.

### UI-001 Build the frontend with plain Vue 3 and Vite, with components copied from govengers/ui

- **Severity:** must
- **Principle:** P2
- **Check:** `ui/package.json` lists a meta-framework on top of Vue (`nuxt`), another view framework (`react`, `svelte`, `@angular/core`), or a UI component library or CSS framework (`quasar`, `@nuxt/ui`, `vuetify`, `primevue`, `element-plus`, `tailwindcss`); [govengers/ui](https://github.com/govengers/ui) listed as a package dependency instead of copied; a component that govengers/ui ships, imported from a package or built again in the project.

The frontend is Vue 3 and TypeScript, built by Vite with Bun. Its components come from govengers/ui, which is not a package: copy the directory you need into the project and keep the header line that names the source commit. A copy is the project's own, so a local fix travels nowhere first and an upstream change breaks nothing. One component set also makes the products of the org look and behave the same.

A new frontend starts with the copy command, `bun copy.ts start <look>` from [govengers.github.io/ui](https://govengers.github.io/ui/), and gets every further piece and page the same way; an agent reads [llms.txt](https://govengers.github.io/ui/llms.txt) first. [INDEX.md](https://github.com/govengers/ui/blob/main/INDEX.md) finds a piece by intent. What copied pieces need (`vue-router`, `vue-i18n`, `date-fns`, the generated livewire client) is not a UI library, and neither is a library for one job no piece covers.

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

### UI-003 Write every script of the frontend in TypeScript and run it with Bun

- **Severity:** must
- **Principle:** P2, P8
- **Check:** a `.mjs`, `.cjs` or `.js` file written by hand under `ui/` or in a script folder of the repo; `node`, `npm`, `npx`, `pnpm` or `yarn` in a `package.json` script, a justfile, a workflow or a document that says how to work here; a `package-lock.json`, `pnpm-lock.yaml` or `yarn.lock` beside `bun.lock`; a build step that turns a script into JavaScript before it runs.

Bun installs, runs scripts and tests, and reads TypeScript as it is written. One runtime means one lock file, one command to learn and types in the scripts, too: what a script reads and writes is checked like the application. What a tool brings itself stays as it is: Vite runs under Node where its own command says so, so code in `vite.config.ts` uses `node:` modules and nothing from `Bun`.

```jsonc
// bad
"scripts": { "import": "node scripts/import.mjs" }

// good
"scripts": { "import": "bun scripts/import.ts" }
```

### UI-004 Let the people who use a product tell it what is wrong, inside the product

- **Severity:** must
- **Principle:** P7
- **Check:** a frontend without "Send feedback" on every page for a signed-in person, or without the page where administrators read and answer it; reports that only go to a mail address, a chat or an outside service; a create endpoint for reports without a body limit or without the actor from the session; the feature switched off in `src/feedback.ts` without a line that says who asked for that.

Who is stopped by a problem reports it in the second it happens or never. govengers/ui brings the whole of it, and a project started with the copy command has it: the form `FeedbackCapture`, which takes the page, the browser, recent errors and a picture along and masks secrets, and the page `Feedback`, where reports are read, answered and closed. The server keeps them in a table of its own like any other business object. It is there in every environment, production included, and is taken out only on request.

```ts
// bad: src/App.vue sends people away
<a href="mailto:support@example.com">Problem?</a>

// good: src/feedback.ts, read by the menu, the router and main.ts
export const feedback = { users: true, commentary: 'dev' }
```

### UI-005 Give developers the spoken commentary on development systems, and nobody else in production

- **Severity:** must
- **Principle:** P3, P10
- **Check:** a frontend without `Commentary` from govengers/ui on its development systems; a tool for developers that decides where it is by a build variable, a host name or a flag of its own instead of `ui/stage.ts`; a server that does not write `<meta name="stage" content="dev">` into `index.html` on a deployed development system, or writes it in production; the commentary open in production to anybody but administrators; a recording, a transcript or a picture from `.feedback/` in the repo, a ticket or a pull request.

Saying "this button is too small" while pointing at it takes a second; writing down which button, on which page, in which file takes minutes, so it does not happen. The tool records voice, pointer and presses on one clock, the dev server puts them into the project, and an agent makes quick fixes and larger tasks of them with the workbook `work-through-feedback`.

One build runs on every system, so the server says which one it is, from its configuration. What nobody has said is production. The voice goes to a transcription service unless the project names one of its own: record on test data.

```go
// good: the server marks its page on a development system
if server.options.Stage == StageDevelopment {
	indexHTML = bytes.Replace(indexHTML, []byte("</head>"), []byte(`<meta name="stage" content="dev"></head>`), 1)
}
```
