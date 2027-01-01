# GoTipe integration skill

Use this skill when you are integrating GoTipe or debugging an app that uses
`@gotipe` packages. To compare two existing files, start with a local diff.
You can do this without installing the plugin.

```sh
diff -u "./original.md" "./saved.md"
```

If a GoTipe save changed unrelated lines, [test the serializer in your project](skills/gotipe/references/content-and-features.md#isolate-a-save-without-editing).
It reads one UTF-8 copy and reports whether a save without edits changed any bytes.
Keep the diff private. It can include the surrounding text.

To try GoTipe before installing the skill, choose an example.

- [Edit a Markdown file in React](https://veniameen.github.io/gotipe-react-markdown-example/editor/?markdown).
  Did an agent move the deadline? Change one word in the updated file and
  [reopen the downloaded copy](#open-a-file-in-react). Check your edit and the new date.
- [Convert Markdown to PDF and editable Word](https://veniameen.github.io/gotipe-node-render-example/).
  Use **Open file** for a UTF-8 copy up to 64 KiB, or **Load example** for a proposal.
  Choose **Create both files**. Download both, change EUR 240 to EUR 250 in the
  sample and export again. Check the revised fee and logo in the PDF and Word table.

The [GoTipe](https://github.com/veniameen/gotipe) integration skill helps an agent
set up an editor in React, Vue, Svelte or Solid. You can also ask for a
[one-word edit](#ask-for-a-small-test), [a check after a rebuild](#check-a-rebuilt-file),
[a local task check](#check-a-local-markdown-plan), [a comparison of two drafts](#check-two-markdown-drafts),
[a test of collaborative undo](#check-whose-edit-undo-removes) or
[a repeatable Node.js export](#check-a-markdown-export-in-nodejs).

## Try it in an existing project

For a single project, use [GitHub CLI](#github-cli) or [npm](#nodejs-and-npm)
in the project root. For a plugin, choose [VS Code](#vs-code) or
[GitHub Copilot CLI](#github-copilot-cli). One copy is enough. Each route
provides the same instructions and three references. Install editor packages
separately when building an app.

### VS Code

[Open the GoTipe plugin installer in VS Code](https://vscode.dev/redirect?url=vscode%3A%2F%2Fchat-plugin%2Finstall%3Fsource%3Dveniameen%252Fgotipe-skills%26plugin%3Dgotipe).
Check that VS Code shows the `gotipe` plugin from `veniameen/gotipe-skills`.
Review the [marketplace](.github/plugin/marketplace.json), [manifest](plugin.json)
and [skill](skills/gotipe/SKILL.md) before you confirm. This plugin contains
instructions only.

The [desktop link](https://code.visualstudio.com/docs/agent-customization/agent-plugins#_share-and-install-plugins-with-deep-links)
requires Copilot Agent Host and `chat.plugins.enabled`. If your browser
stays on the page, use the [Copilot CLI](#github-copilot-cli) in a terminal
where your organization allows plugins.

Try this in a fresh chat with no private files attached.

> My GoTipe app saved a Markdown file. I have the original and the saved copy.
> One task changed from [ ] to [x]. The owner column of a table may have
> changed too. Show me how to check both changes locally. Use example paths
> and leave my files alone.

[Compare two 118-byte files](https://github.com/veniameen/gotipe-react-markdown-example#check-a-table-after-a-task-edit).
Moving one backslash changes the owner from `Jo` to `Beta | Jo` without
changing the file size. The intended edit changes only byte 23.

### GitHub Copilot CLI

Review the [skill](skills/gotipe/SKILL.md), [plugin](plugin.json) and
[GoTipe marketplace](.github/plugin/marketplace.json) before installing.
Use a single copy if you already have the skill in your project.

```sh
copilot plugin marketplace add veniameen/gotipe-skills
copilot plugin install gotipe@gotipe-skills
copilot plugin list --json
```

Look for the enabled `gotipe` plugin from `gotipe-skills`. The plugin provides
instructions only. The offline checker is a separate download with a checksum.

> A release checklist has two tasks named Check the links. I picked the Mobile
> task on line 4 of the original. Use the gotipe skill to show how to verify
> that my edited copy ticks just that box. Give me the command without reading
> or changing my files.

[See the four-line example](https://github.com/openai/codex/discussions/71778).
If the file changed since you chose line 4, check the heading in the current
original first. A line number alone cannot identify a task across revisions.

### GitHub CLI

Preview the instructions with
[GitHub CLI](https://cli.github.com/manual/gh_skill_preview). The skill includes three
references on [setup](skills/gotipe/references/setup.md),
[content and features](skills/gotipe/references/content-and-features.md) and
[package licenses](skills/gotipe/references/packages-and-licensing.md).

```sh
gh skill preview veniameen/gotipe-skills gotipe
```

To install the reviewed skill for this project with GitHub CLI 2.107.0, run

```sh
gh skill install veniameen/gotipe-skills gotipe --agent codex --scope project
```

For GitHub Copilot or Cursor, replace `codex` with `github-copilot` or `cursor`.
These targets share `.agents/skills/gotipe` at project scope. Install once.
To keep a reviewed revision across skill updates, preview `gotipe@COMMIT_SHA`,
then use `gotipe --pin COMMIT_SHA` in the install command. Replace `COMMIT_SHA` with
the full commit ID. With GitHub CLI 2.107.0, installing `gotipe@COMMIT_SHA` selects
that version but leaves the skill unpinned. Check the result with
`gh skill list --agent codex --scope project --json skillName,version,pinned`.

### Node.js and npm

If `gh` reports `unknown command "skill"`, use Node.js 22.20 or newer and npm.
You can install directly from GitHub even if a directory search for GoTipe
comes up empty. Preview the available skills first.

```sh
npx --yes skills@1.12.2 add veniameen/gotipe-skills --list
```

**Already have a copy?** Run `npx --yes skills@1.12.2 list --json` in your
project. Find the `gotipe` entry with scope `project`. Keep the output private
because it includes local paths. A source of `gotipe.com` means the CLI
installed the website archive. That archive can lag behind GitHub.

If the status is `modified`, save your changes outside the skill directory
and compare them with [the GitHub version](skills/gotipe) before replacing
anything. Check for local files in `.agents/skills/gotipe` even if the CLI
has no entry for the folder.

Review [the instructions](skills/gotipe/SKILL.md) and their references. To
install in a clean project or replace a copy you have backed up, run the
following commands. The first skips confirmation. The [skills CLI](https://skills.sh/docs/cli)
supports `DISABLE_TELEMETRY=1` to opt out of usage reporting.

```sh
npx --yes skills@1.12.2 add veniameen/gotipe-skills --skill gotipe --agent codex --copy --yes
npx --yes skills@1.12.2 list --json
```

Look for source `veniameen/gotipe-skills`, status `tracked` and scope
`project`. In a clean project this copies four files into
`.agents/skills/gotipe` and creates `skills-lock.json`.

## Ask for a small test

> Use the gotipe skill to write a Node.js test with `@gotipe/markdown@0.1.4`.
> Parse the string `"*   Test the résumé\r\n\r\nStatus: queued.\r\n"` and keep its
> source snapshot. Change `queued` to `ready` in the parsed paragraph.
> Compare `serializeMarkdown(revised, snapshot).text` with the expected UTF-8 bytes.
> Show the first difference if the test fails.

The expected result is 41 bytes. The spaces after the asterisk and all three CRLF
line endings should survive. The [worked example](https://gotipe.com/docs/guides/edit-markdown-without-reformatting/)
tests a longer release note with a heading and front matter.

<details>
<summary>Check the agent’s answer with Node.js 24</summary>

In a POSIX shell, start in a new, empty directory. The explicit npm prefix keeps
the dependency in this directory even if the parent is a Node.js project. The
example edits a copy of the parsed data. Its block indexes apply to this note.

```sh
npm install --prefix . --no-save --ignore-scripts --no-audit --no-fund @gotipe/markdown@0.1.4
node --input-type=module <<'JS'
import assert from "node:assert/strict";
import { parseMarkdown, serializeMarkdown } from "@gotipe/markdown";

const source = "*   Test the résumé\r\n\r\nStatus: queued.\r\n";
const { doc, snapshot } = parseMarkdown(source);
const revised = structuredClone(doc);
const span = revised.blocks[1].content[0];
assert.equal(span.text, "Status: queued.");
span.text = "Status: ready.";

const actual = Buffer.from(serializeMarkdown(revised, snapshot).text);
const expected = Buffer.from(source.replace("queued", "ready"));
assert.equal(expected.length, 41);
assert.deepEqual(actual, expected);
console.log("All 41 bytes match.");
JS
```

</details>

The editor can reuse the original bytes of unchanged blocks
when the surrounding syntax allows it. Check the diff before overwriting a file,
especially when editing [Pandoc markup](https://gotipe.com/docs/conversion/markdown/#check-a-pandoc-span-before-saving).

The skill installs instructions. GoTipe is [free under MIT](skills/gotipe/references/packages-and-licensing.md#licensing),
including the ready-made React editor, themes and AI controls. In existing projects,
check the lockfile. The first MIT versions of `@gotipe/block-editor`, `@gotipe/theme`
and `@gotipe/ai-ui` are 0.1.7.

## Check whose edit Undo removes

> Use the GoTipe skill to run two React editors on one page without a sync
> server. Have each person edit the same sentence. What stays on both screens
> when the first person presses Undo?

In the [local example](https://github.com/veniameen/gotipe-collaboration-restore-example/tree/main/react),
Alice adds a time and Bob adds the word Main. Undo in Alice should remove only
the time. Redo in Alice, then undo in Bob. Now the time stays and Main disappears.

The [setup and test](skills/gotipe/SKILL.md#sync-two-react-editors-on-one-page)
use MIT packages. The two editors exchange updates in memory. Reloading the page
discards their edits.

## Check two Markdown drafts

Suppose you change the release date and an agent changes the reviewer.
Can you reopen the note with both edits and the original YAML header?

[Download the offline ZIP](https://gotipe.com/examples/gotipe-two-drafts.zip) and
verify the [SHA-256 checksum](https://gotipe.com/examples/gotipe-two-drafts.zip.sha256).
Extract into a fresh folder. In `gotipe-two-drafts`, use Node.js 24.
The dependencies are included. Give the agent this prompt if you only want a command.

> Give me the command to verify two independent edits to one Markdown note.
> Use placeholder paths, original first. Leave the files on my computer.
> What would a pass tell me?

The [skill](skills/gotipe/SKILL.md#check-two-markdown-drafts) uses this command.

```sh
node reopen-collaborative-markdown.mjs --merge "../PLAN.md" "../DATE.md" "../REVIEW.md"
```

Substitute your paths locally. Both copies must start from the same original.
Each changes one plain, single-line paragraph in a different place. Leave all
other bytes alone. Use UTF-8 files up to 64 KiB each. PASS verifies the edits
after reopening in both delivery orders. The check writes no files. On SKIP
or REVIEW, compare the copies yourself.

[Ask about your own edit](https://github.com/veniameen/gotipe/issues/new?template=integration_help.yml).
What needed to survive, and what did? Omit document text, names and paths.

## Check a Markdown export in Node.js

Use Node.js 24. [Install the skill](#try-it-in-an-existing-project) in the project
first. Ask the agent to put the example in a new private folder outside Git.

> Use the gotipe skill to download and verify the
> [Markdown example](https://gotipe.com/docs/conversion/overview/#convert-markdown-to-pdf-and-docx-in-nodejs).
> Export the sample proposal to PDF and DOCX. Change just the site visit fee
> from EUR 240 to EUR 250 in the local Markdown file and export it again.
> Check the table and logo in both formats. Show me where to find all four files.

The second row and the third row should still read EUR 120 and EUR 90.
Open the first pair to check that the original quote is still there.

### Export your own proposal

For the [standalone ZIP](https://gotipe.com/examples/gotipe-markdown-export.zip)
([checksum](https://gotipe.com/examples/gotipe-markdown-export.zip.sha256)), put a copy of
your UTF-8 Markdown and a logo beside the extracted folder. For the
[full Node.js project](https://github.com/veniameen/gotipe-node-render-example#export-a-proposal-with-your-own-logo),
put them beside the repository folder. Keep the files outside Git.

For a logo, place `![Logo](./logo.png)` on its own line with a blank line on each side.
For a [note without images](https://github.com/veniameen/gotipe-node-render-example#export-your-own-markdown-file), skip the logo.
From `markdown-to-pdf-docx`, run `npm ci --ignore-scripts --no-audit --no-fund` once.
Then use the command for your download. To keep file contents out of the chat,
run the command yourself. Keep your shell history private.

| Download | Proposal with a local logo | Note without images |
| --- | --- | --- |
| Standalone ZIP | `node with-logo.mjs "../My proposal.md" "../logo.png"` | `node export.mjs --input "../My note.md"` |
| Full Node.js project | `node with-logo.mjs "../../My proposal.md" "../../logo.png"` | `node export.mjs --input "../../My note.md"` |

Open `document.pdf` and `document.docx` from the same new `review-*` folder.
Check a line from the note or the logo and the fee. Editing a Word cell won't
update the PDF. Apply approved changes to the Markdown copy and export again.
Keep both versions. In the full project you can also
[compare the attachments with a fresh export](https://github.com/veniameen/gotipe-node-render-example#check-a-pdf-and-docx-before-sending).

[Did the change reach both files?](https://github.com/veniameen/gotipe/issues/new?template=integration_help.yml&title=Local%20proposal%20export)
Say which download you used and what happened. This is public.
Omit file names, attachments, paths, client details and prices.

For Markdown supplied by your application, see the [Node module](skills/gotipe/references/content-and-features.md#markdown-to-pdf-and-docx-in-nodejs)
and the [server guide](https://gotipe.com/docs/conversion/server/).

## Check one edit in an existing React app

In an existing React TypeScript app with shadcn/ui, inspect the MIT component
in the GitHub registry before you install it. You can run these commands even
when the MCP server reports `NOT_CONFIGURED` for `@gotipe`.

```sh
npx shadcn@4.24.1 view veniameen/gotipe/markdown-file
npx shadcn@4.24.1 add veniameen/gotipe/markdown-file --dry-run
```

Look for one file and three dependencies, `@gotipe/core`, `@gotipe/markdown`
and `@gotipe/react`. The path follows `aliases.components`. In a Vite app where
`@` resolves to `src` and the alias is `@/widgets`, the file goes in
`src/widgets/markdown-file.tsx`.

If that path is free, run the add command without `--dry-run`. If the preview
says `overwrite`, replace `--dry-run` with `--diff` to see which lines would
change. Merge the changes you want to keep. Both previews leave the file alone.

Here is a request you can give your agent.

> Use the gotipe skill to add MarkdownFile from the veniameen/gotipe GitHub
> registry. Keep my entry point, React versions and registry settings. If the
> target already exists, show me the diff before changing it. With sample data
> only, record both arguments to onSave in memory. Check the first edit and
> undo in an empty file and a file with only a YAML header. Type 1 at the end
> of Draft A in the React guide's sample Note and undo. Check the file ID,
> saved text and editor focus.

For the empty note, try `source=""`. Type `1` and expect `"1\n"`. Undo should
restore `""`. Now repeat with [just a YAML header](skills/gotipe/references/setup.md#the-first-edit-in-an-empty-file)
and check that the trailing blank line comes back.

Use [the sample Note](https://gotipe.com/docs/frameworks/react/#add-markdownfile-to-an-existing-app)
with sample text only. Look for this pair after typing, including the final newline.

```json
["release.md", "---\ntitle: Release\n---\n\n__Keep this__\n\nDraft A1\n"]
```

Undo should restore `Draft A` and leave the cursor in the editor. Installing from
GitHub leaves your registry settings alone. To enable [future searches through shadcn MCP](https://gotipe.com/docs/getting-started/installation/#find-the-editor-with-shadcn-mcp),
follow the registry setup in the guide. For a manual install, [copy the component](skills/gotipe/references/setup.md#headless-react)
and [connect it to your app](https://github.com/veniameen/gotipe-react-markdown-example#use-markdownfile-in-your-react-app).

[Share your result on GitHub](https://github.com/veniameen/gotipe/issues/new?template=example_result.yml&title=React%20MarkdownFile%20with%20shadcn).
Mention your shadcn version and the first unexpected change, if any. Reports
are public. Leave out private files, paths and credentials.

## Add the toolbar to an existing React app

In a TypeScript app with shadcn/ui, inspect the component on GitHub and
check the destination before installing it.

```sh
npx shadcn@4.24.1 view veniameen/gotipe/block-editor
npx shadcn@4.24.1 add veniameen/gotipe/block-editor --dry-run
```

If the preview shows a new file, run the second command again without
`--dry-run`. If it shows an overwrite, replace `--dry-run` with `--diff`
and merge the changes by hand to keep your edits. Import the named `Editor`
from the path in the preview. In `onChange(editor)`, read `editor.getMarkdown()`.

## Try a React project

Ask the agent to compare the two notes in the [React and Vite project](https://gotipe.com/docs/frameworks/react/#run-a-react-markdown-editor-in-vite).
The project includes a lockfile and uses the MIT adapter. After switching notes, check
that both YAML titles and the different line endings survived. Reloading resets both notes.

### Check React Markdown autosave after a reload

[Try tab autosave](https://veniameen.github.io/gotipe-react-markdown-example/?autosave=tab) or
[download the project and tests](https://veniameen.github.io/gotipe-react-markdown-example/gotipe-react-autosave.zip)
([SHA-256](https://veniameen.github.io/gotipe-react-markdown-example/gotipe-react-autosave.zip.sha256)).
Use sample notes. In the extracted project, install the skill and try this request.

> Use the gotipe skill to run this project with Node.js 24. Compare the plain Vite URL
> with `?autosave=tab` in a fresh tab. Append 1 to Draft A and 2 to Draft B. Reload,
> reopen both notes and show me the two saved Markdown strings for each mode.
> If you cannot run a browser, give me the steps and say what remains untested.

The plain URL restores the samples. In the tab demo, look for **Draft A1** and
**Draft B2** with their original titles and line endings. The app keeps temporary
drafts in `sessionStorage`. It never writes to the original files.

### Check a local Markdown plan

For a private file, you can ask for instructions alone. Run the command yourself
in a local terminal. Keep the actual path and document out of the conversation.

> Use the gotipe skill. How can I check whether toggling a task on line 5
> changes anything else after I reopen my Markdown file? Give me the offline
> command with a placeholder path. Don't open my file or run the command.

[Download the offline plan check (ZIP)](https://veniameen.github.io/gotipe-react-markdown-example/gotipe-markdown-check.zip)
and verify its [SHA-256 checksum](https://veniameen.github.io/gotipe-react-markdown-example/gotipe-markdown-check.zip.sha256).
Extract into a fresh folder. In `gotipe-markdown-check` with Node.js 22, 24 or 26 you can
run the [check](https://github.com/veniameen/gotipe-react-markdown-example#check-your-own-markdown-plan)
without installing packages or uploading the plan.

**Which line do I need?** Run this locally with the path to your copy.

```sh
node scripts/check-plan.mjs "../My plan.md" --task-lines
```

You get line numbers without task text. “No edit was tested” means you still
need to try the change. Open the file in your editor and check the label on
the row you want. Keep that number private if you like. For example, if the
task is on line 5, run

```sh
node scripts/check-plan.mjs "../My plan.md" --toggle 5 --summary
```

Replace the path and line number locally. Count from 1, including any YAML header
and blank lines. Choose a single-line task or subtask. GoTipe toggles
the box in memory and leaves your file alone. Look for three passes covering the
original save, the one changed checkbox and a save after reopening. If you see
`SKIP edit`, the toggle is unverified. Run locally without `--summary` for line hints.

If you want to tick the box, use `--check 5`. To clear it use `--uncheck 5`.
An already checked box returns `SKIP` with `--check`. A one-file test simulates
the change in memory.

**Did your agent tick the right box?** Use the original and the agent's copy.
For a task on line 5 in the original, run

```sh
node scripts/check-plan.mjs "../My plan.md" --expect "../Edited plan.md" --check 5 --summary
```

Replace the paths and line number locally. If the agent changed a different box
or cleared one, the checker returns `SKIP`. Use `--uncheck 5` to verify that the agent cleared it.

For a nested example, run `node scripts/check-plan.mjs samples/SUBTASKS.md --toggle 5`.
Only the subtask changes. Its parent stays open.

Check the label on that line in the latest file. If an agent added a heading,
line 5 could now point to a different task and still pass. To check the task
you meant, make a fresh copy and toggle just its box in the copy.

```sh
node scripts/check-plan.mjs "../My plan.md" --expect "../Edited plan.md" --summary
```

Replace both paths locally. The checker replays the difference in memory.
Neither file changes. Keep both files out of the chat.

If an agent changed the YAML front matter while you edited a sentence, ask
the skill for a command using all three versions. Try the files in the ZIP.

```sh
node scripts/check-plan.mjs samples/PLAN.md --expect samples/EDITED.md --latest samples/LATEST.md
```

Look for `PASS your edit on line 9` between the two passing save checks.
The agent moved the meeting to 17:00. Your draft says “Confirm the schedule”.
Decide whether you meant to confirm the new time before saving. For your own
files use the original, your draft with its original header and the current
disk copy in that order. Add `--summary` to hide positions. A change to the
body on disk stops the check. The host must still verify the revision when writing.

**Two tasks with the same label?** In [the release example](https://github.com/veniameen/gotipe-react-markdown-example#did-the-agent-check-the-right-box),
both teams have to check their links. The draft ticks the Mobile task.
An extra YAML field in the copy on disk pushes that task down one line.

```sh
node scripts/check-plan.mjs samples/RELEASE.md --expect samples/CHECKED.md --latest samples/UPDATED.md --check 9
```

Use the **original** line number. Look for three passes including
`PASS checkbox checked on line 10 (original line 9)`. Try `--check 6` for the
Website task. That should skip. For your own files replace the paths and
append `--summary` to keep positions out of the result.

[Comment on the existing Markdown thread](https://github.com/veniameen/gotipe/issues/2)
or [open an integration question](https://github.com/veniameen/gotipe/issues/new?template=integration_help.yml&title=Markdown%20task%20check).
One sentence about what you tried and what survived on your own file is enough.
The issue is public. Leave out file names, paths, document text and terminal output.

#### Check a rebuilt file

> I asked the agent to move a deadline from Friday to Monday. The page shows
> Monday, but the build still produced an extra diff. Can you tell me how to
> compare the original, my approved draft and the build output locally?
> Give me a command with placeholders. Leave my files closed.

Try the [three files in the offline ZIP](https://veniameen.github.io/gotipe-react-markdown-example/#check-a-rebuild)
from the extracted `gotipe-markdown-check` directory.

```sh
node scripts/check-plan.mjs samples/BEFORE.md --expect samples/DRAFT.md --one-word --summary
node scripts/check-plan.mjs samples/BEFORE.md --expect samples/DRAFT.md --one-word --saved samples/BUILD.md --summary
```

The draft passes. The second command reports `REVIEW saved file` and exits
with code 1. The build advanced a YAML timestamp by one second. The body
still matches the draft.

For your own check, replace the three paths with separate copies. Check
the local diff to see which word changed. A single substitution of the wrong
name can also pass. Look for `PASS saved file` after the three replay checks
before relying on the output. If the timestamp and word both changed in
the draft, the single-word check returns `SKIP edit`. No files are modified.

#### Check the word you requested

Suppose you asked an agent to move a deadline. Changing Sam to Jo in
`Ship Friday with Sam.` also passes a one-word check. Decide what should
change first. Put `1 Friday Monday` on a line in a separate local `CHANGE.txt`.
The original line number starts at 1 and includes YAML and blank lines.
The old word must appear exactly once on that line with matching case.

Try the included files from the extracted [checker](#check-a-local-markdown-plan).

```sh
node scripts/check-plan.mjs samples/FRIDAY.md --expect samples/MONDAY.md --word-plan samples/CHANGE.txt --summary
```

For your own file, keep the plan independent of the draft. Put the original,
draft, instruction and actual build output beside the checker directory.

```sh
node scripts/check-plan.mjs "../ORIGINAL.md" --expect "../DRAFT.md" --word-plan "../CHANGE.txt" --saved "../BUILD.md" --summary
```

Look for four passes including `PASS planned word` and `PASS saved file`.
The same plan works with `Due __Friday__ at noon.` on the first line.
A draft that changes only the name gets `SKIP edit` (exit 2). A later timestamp
in the build alone gets `REVIEW saved file` (exit 1). Keep the files private.

#### Let a local agent run the check

If you want the agent to work on a file you select, try one of these prompts.

> Run `node scripts/check-plan.mjs` first. Use my chosen file in place of
> `../PLAN.md` in `node scripts/check-plan.mjs ../PLAN.md`. Tell me whether the first
> save, one insertion and a second save all match. Keep the original file unchanged.
> If you get REVIEW, report the byte and line number without showing any of the text.
> If you get SKIP, tell me which part the checker could not test.

If you want to check a particular paragraph, choose the line yourself.
For instance, on line 12 of a local file you could ask for a short result.

> Run `node scripts/check-plan.mjs "../PLAN.md" 12 --summary` with my chosen
> file. Check whether a one-word insertion leaves the rest of the file intact
> after reopening. Omit the command, file path, document text and positions
> from your reply. If it skips that line, leave the question open.

For a task, give the local agent the file and the line number.

> Run `node scripts/check-plan.mjs "../My plan.md" --toggle 5 --summary` with my
> selected path and line. Check whether only the box changed and whether the same
> bytes survived reopening. Keep the file unchanged. Leave paths and document
> text out of your reply.

To compare two versions of a checklist, keep the original and make a copy.
Check or uncheck one single-line task or subtask. To test a label instead,
change the first word of a top-level item and leave the checkbox intact.

For a wrapped paragraph in a plan or
[agent instructions](https://github.com/veniameen/gotipe-react-markdown-example#check-agentsmd-or-skillmd),
change one plain word on a single source line. Keep all line breaks.
Only use copies you choose. Ask the agent to compare the files locally.

> Run `node scripts/check-plan.mjs ../PLAN.md --expect ../EDITED.md` with my two
> copies. Does the first edit match the expected bytes? Check whether the first
> unexpected difference is on another line. Keep paths and text private. If the
> check skips my edit, report the hint and leave the result unverified.

## Edit a copy in Vue

[Download a single HTML file](https://veniameen.github.io/gotipe-vue-headless-example/#offline)
and check [its checksum](https://veniameen.github.io/gotipe-vue-headless-example/Open.html.sha256).
Open `Open.html` on desktop to [edit a Markdown copy offline](https://github.com/veniameen/gotipe-vue-headless-example#edit-a-copy-offline).
After saving, select the copy in the same tab to verify the change.

## Open a file in React

[Open the React editor](https://veniameen.github.io/gotipe-react-markdown-example/editor/?markdown)
without installing the skill or signing in. Tick **Review the release notes** in
the sample, then choose **Save a copy**. Use **Open .md** to reopen the downloaded
`note-copy.md`. Is the task still checked?

To try your own plan, start with **Open .md** and choose a trusted UTF-8 `.md`
file up to 1 MiB. Change a word in a heading or tick a task. Choose **Save a copy**
at the top, then compare the download with the original locally.
On desktop, **Ctrl+S** saves a copy without scrolling. On Mac, use **⌘S**.
The editor skips external images. Following a link can open another site.

How did the edit go? [Choose one answer in Google Forms](https://docs.google.com/forms/d/e/1FAIpQLSd_CdryJMyw_1_iylJK2gUJvXXh-iW1sQ2OmncSuA1cu9CBGg/viewform).
The answer goes to the GoTipe team. No sign-in, email address or file required.

The ready React UI is free under MIT starting with `@gotipe/block-editor` 0.1.7.
If an agent quotes older commercial terms, [check the versions in your lockfile](skills/gotipe/references/packages-and-licensing.md#licensing)
and read the license shipped with each installed package.

Ask your agent to try the [Vite file example](skills/gotipe/references/setup.md#open-and-save-a-markdown-file-in-the-ready-react-editor).

> Use the gotipe skill in a new Vite starter. Open a temporary Markdown file with one
> unchecked task. Check it and save a copy. Compare both files byte for byte and reopen
> the download. Did only the space in the checkbox change? Leave my own files alone.

To run the same example locally, use `npm run markdown` in the installed
[GitHub starter](https://github.com/veniameen/gotipe/tree/main/examples/vite-react#open-a-markdown-file).
Use Ctrl+O (⌘O on Mac) to open a local note and Ctrl+S (⌘S on Mac) to download a copy.
[Tell us what changed](https://github.com/veniameen/gotipe/issues/2) if you tried it on your own task.
Keep filenames and document text private.

## Start from a React template

[Try the two notes in your browser](https://veniameen.github.io/gotipe-react-markdown-example/).
To change the code, open the [React Markdown template](https://github.com/veniameen/gotipe-react-markdown-example)
and choose **Use this template** → **Create a new repository**. Clone your copy,
run `npm ci --ignore-scripts` with Node.js 24 and install the skill in that project
as described above.

> Use the gotipe skill in this React project. Add c.md from the README to the notes
> in src/App.tsx. Keep the two existing strings and the save handler intact.
> Run npm run build. Explain which saved strings should change if I append 3 to
> Draft C, switch to a.md and come back.

Run `npm run dev` and open the local address. Try the edit in **c.md**.
After the round trip, only the third string should have changed. Look for
`title: Gamma`, `__Keep this too__` and `Draft C3`. Reloading resets all three files.

## Source

The [upstream plugin manifest](https://github.com/veniameen/gotipe/blob/5ddea0d649ecebed4af702d5d233ebfe8355884e/.agents/.claude-plugin/plugin.json)
identifies the skill as MIT licensed. See the [original license notice](https://github.com/veniameen/gotipe/blob/5ddea0d649ecebed4af702d5d233ebfe8355884e/LICENSE-MIT).

The [integration skill](skills/gotipe/SKILL.md) and its references come from the
[GoTipe source tree](https://github.com/veniameen/gotipe/tree/5ddea0d649ecebed4af702d5d233ebfe8355884e/.agents/skills/gotipe).
This repository exposes the same files at the standard `skills/gotipe` path for
GitHub CLI discovery. File corrections belong in the [main repository](https://github.com/veniameen/gotipe/issues).
