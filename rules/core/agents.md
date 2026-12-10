# Agent instructions (`AGT`)

Profile: core

The **instruction file** is what a coding agent loads into every session: `AGENTS.md`, or `CLAUDE.md` in a repo that has only that, with every file it imports (`@AGENTS.md`). An **area document** says how one part of the repo works (`docs/<area>.md`). The rules apply to a repo that has an instruction file; a library whose README says everything needs none.

### AGT-001 Keep the instruction file a core under a byte budget

- **Severity:** should
- **Principle:** P1, P8
- **Check:** the instruction file is larger than its budget (16 KB, or the lower one the repo sets); it explains how an area works (the internals of a package, a protocol, a pipeline job by job) where it could name the document that does; no test fails when the file grows past the budget.

Every byte of the instruction file is read in every session and by every subagent, whatever the task, and a long file buries the few rules that hold everywhere. It holds what every task needs: what the repo is, the everyday commands, the rules whose breach fails a review in one line each, and the routing table (AGT-002). A sentence that asks for a short file does not keep it short: one instruction file reached 205 KB, because every change appended its design to it and nothing failed. A test keeps it (the example under AGT-002).

```markdown
<!-- bad: a wish -->
Keep this file short.

<!-- good: the budget and what holds it -->
This file stays under 16 KB (`TestTheInstructionFileStaysACore`). How an area works goes into its document under `docs/`.
```

### AGT-002 Route to the area documents in a table that names every one of them

- **Severity:** should
- **Principle:** P3, P8
- **Check:** an area document that no row of the instruction file's routing table names; a row that names a document that does not exist; rows that list documents without the task or the path they are read for; no test compares the table with the directory.

The table is how an agent gets from its task to the one or two documents it needs, so a row starts from the task or the path ("a migration", "`internal/session`"), not from the document. A document without a row is never read, and a row without a document sends the reader nowhere. One test holds the budget and the table:

```go
const instructionFileBudget = 16 << 10

var routedDocument = regexp.MustCompile("`(docs/[A-Za-z0-9_./-]+\\.md)`")

func TestTheInstructionFileStaysACore(t *testing.T) {
    t.Parallel()
    instructions, err := os.ReadFile("AGENTS.md")
    require.NoError(t, err)
    require.LessOrEqual(t, len(instructions), instructionFileBudget, "how an area works goes into its document under docs/")

    routed := map[string]bool{}
    for _, match := range routedDocument.FindAllSubmatch(instructions, -1) {
        routed[string(match[1])] = true
        require.FileExists(t, string(match[1]), "AGENTS.md routes to a document that does not exist")
    }
    documents, err := filepath.Glob("docs/*.md")
    require.NoError(t, err)
    for _, document := range documents {
        require.True(t, routed[document], "%s has no row in AGENTS.md", document)
    }
}
```

The test lives in the package at the repository root, so both paths are relative to it. It is hermetic (TST-013): it reads files of its own module only.

### AGT-003 Describe a change in its area document, in the same change

- **Severity:** should
- **Principle:** P1
- **Check:** a change that alters behavior an area document describes and leaves the document as it was; a change that adds the description of its design to the instruction file; a brief for an implementing or reviewing agent (a skill, a prompt) that names the instruction file as the place to document a change.

A document that lags the code is trusted once. The instruction file gets a line only for a rule that holds everywhere, an everyday command or a routing row; a new area gets a new document and its row. The briefs decide where the text goes: an agent documents where its brief points, in every change, so a brief that points at the instruction file undoes AGT-001 one pull request at a time.

```markdown
<!-- bad: the implementer's brief -->
Document the new behavior in AGENTS.md.

<!-- good -->
Edit the changed behavior into its document under `docs/` in the same commit. AGENTS.md gets a line only for a new rule that holds everywhere, an everyday command or a routing row.
```
