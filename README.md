# Prompt Template Playground in the Registry UI

Design proposal for the Apicurio Registry LFX Mentorship Term 3 2026 project ([cncf/mentoring #1916](https://github.com/cncf/mentoring/issues/1916), upstream issue [Apicurio/apicurio-registry#8425](https://github.com/Apicurio/apicurio-registry/issues/8425)).

Author: Shuban Mutagi ([@Shubb07](https://github.com/Shubb07))

---

## 1. Abstract

Apicurio Registry stores prompt templates as versioned artifacts today. The backend has the render endpoint, the schema validation, and the versioning story. The UI has a viewer and a form-based test panel, but the actual authoring experience is not there yet. You can look at a template and fire a render, but you can't edit it in the browser, watch it change as you type, save and replay test inputs, or compare renders across versions. This proposal covers building that missing authoring experience as a proper playground inside the Registry UI, so someone iterating on a prompt template can do the whole loop (edit, render, compare, save) without ever opening the raw JSON.

## 2. Current state of the prompt template UI

The prompt template UI today lives in `ui/ui-app/src/app/components/promptTemplate/`. It ships two React components used by the version page's Documentation tab: `PromptTemplateViewer` and `PromptTemplateTestPanel`. Both are wrapped by `PromptTemplateVisualizer`, which pulls `spec` from the artifact content and forwards it in.

`PromptTemplateViewer` is read-only. It shows the template body with `{{variable}}` placeholders highlighted (via a small `tokenizeTemplate` helper in `PromptTemplateViewer.utils.ts`), plus a Variables table with columns for name, type, required, default, allowed values, range, and description. I've contributed several of those columns and cells directly (#8942 for object/array defaults, and #9499 for the numeric range column I just landed; #9252 added the enum chips).

`PromptTemplateTestPanel` auto-generates a form using the reconciled variables list (declared variables in the schema plus template-detected variables, joined by `reconcileTemplateVariables` in `promptTemplateVariables.ts`). One input per variable, typed by the variable's declared type: Checkbox for booleans, number input for integer/number, TextArea for object/array, TextInput for strings. Hitting **Render** posts values to `/apis/registry/v3/groups/{groupId}/artifacts/{artifactId}/versions/{version}/render`, and the response is dropped into a plain `<div>` below the form. State lives in `usePromptTemplateTestPanelState`, which also handles version-identity resets to avoid stale renders bleeding across artifacts, and stale-response guarding for concurrent Render calls.

That's the whole surface: viewer, form, render button, output block. No editor. No live preview. No persistence between page loads. No version comparison. Everything past looking and firing a render still requires editing the raw JSON on the Content tab, which is where the gaps in the next section come from.

## 3. Gaps

The gaps below come straight from working in this area for the past month. Each one is something I personally hit or watched the code force on the user.

**No editing in the UI.** To change a template you open the Content tab, hand-edit a JSON blob (template text embedded as an escaped string inside it), and upload a new version. Any typo in the JSON structure fails the upload. There's no syntax highlighting for the template while editing, no visibility into the variables schema while you type. For a registry whose whole pitch is "manage your prompt templates properly," the actual editing flow is the weakest part of the loop.

**No live feedback.** The test panel is click-driven. Change a value, click Render, wait, read. That's fine for one check, but prompt iteration is dozens of small tweaks in a row. Every tweak costs a click and a round trip before you see anything. Playground-style tools (OpenAI's playground, Anthropic's console) made continuous feedback the default years ago, and it's what people expect now.

**Nothing persists.** Fill six variables in the test panel, refresh the page, everything is gone. There's no way to name a set of inputs ("angry customer case", "long document case") and come back to it. Real testing means running the same template against a handful of representative inputs every time it changes, and today the UI makes you retype them from memory.

**No cross-version comparison.** Versioning is the registry's core feature, but the UI can't answer the most natural question versioning raises: what does v3 produce that v2 didn't, given the same inputs? Today you'd render each version separately and eyeball the outputs in two tabs.

**Small correctness debt in the existing panel.** While working here I kept finding and fixing edge cases: async-loaded variables not binding (#8766), boolean label duplication (#8817), object defaults mangled (#8942), raw JSON input reformatting mid-type (#9643, in review). The pattern is that the test panel was built as a demo surface, not an authoring surface. The playground work is the excuse to give this area the structural attention it needs.

## 4. Proposed design overview

Four subsystems, built in this order:

- **A. Interactive editor.** Edit the template body and the variables schema in the browser, with the same highlighting the viewer already has, and create a new version from the result. This replaces hand-editing JSON as the authoring entry point.
- **B. Live preview.** As the template or the variable values change, the rendered output updates without clicking Render. The test panel's render loop becomes continuous instead of click-driven.
- **C. Saved scenarios.** Name and save a set of variable values, list saved scenarios, load one with a click. Scenarios are the reusable test inputs that make D meaningful.
- **D. Version diff.** Pick two versions and a scenario, see both rendered outputs side by side with differences highlighted.

The order is dependency-driven, not preference-driven. B needs A's editing surface to have something to preview against. C is only worth building once B makes repeated rendering cheap. D needs C because comparing versions is only meaningful when both render from the same inputs. Each subsystem lands as its own reviewable PR (or a few small ones), the same way I've been shipping fixes, so the project stays mergeable at every step and nothing depends on a big-bang final merge.

One boundary decision up front: everything in this proposal stays inside `ui/ui-app`. The backend render endpoint, validation, and versioning already do what the playground needs. If a real backend gap shows up (D might want a batch render endpoint, discussed in section 8), the default is to work around it in the UI first and file the backend issue separately, so the mentorship scope doesn't quietly double.

## 5. Subsystem A: Interactive editor

**What it is.** An Edit mode for the prompt template surface: edit the template body with highlighting, edit the variables schema through a form (not raw JSON), validate as you go, and create a new draft version from the result.

### Approach options for the template body editor

**Option 1: Monaco.** The app already ships Monaco. The Content tab uses it through `@patternfly/react-code-editor`, which is a PatternFly wrapper around `@monaco-editor/react`, and both are already in the bundle. Using it costs no new dependency, and I'd register a small custom language definition for handlebars-style tokens so `{{variable}}` and `{{#if}}` blocks get colored the same way the viewer's `tokenizeTemplate` classifies them today (plain, variable, block).

**Option 2: CodeMirror.** Lighter than Monaco and nicer for inline widgets, but it's a new dependency in an app that already carries Monaco. Two editor frameworks in one bundle is hard to justify to reviewers, and PatternFly has no wrapper for it, so I'd also be hand-rolling the theming.

**Option 3: A plain textarea with an overlay for highlighting.** Smallest footprint, but overlay highlighting (transparent textarea over a colored pre block) is fragile with scrolling, IME input, and word wrap. I fixed enough textarea edge cases in this exact panel (#9643) to not want to build an editor on one.

**Choice: Monaco.** It's already there, the Content tab proves it works in this app, and the custom-language piece is small because `tokenizeTemplate` already defines the token classes. If a mentor prefers to keep the playground lighter, the fallback is the plain PatternFly TextArea without highlighting for the first iteration, since the editor's value is mostly in the loop with live preview, not in the coloring.

**The variables schema editor** is a form, not a code editor. The repo already has this pattern: the agent card components (`SkillEditor`, `CapabilityEditor`) edit structured sub-objects through PatternFly forms. I'd follow the same shape for variables: a list of variable rows with name, type, required, default, description, and the constraint fields (enum, minimum, maximum) that I already know from the viewer side. `reconcileTemplateVariables` gives a free authoring aid here: it already detects variables used in the template but missing from the schema, and the editor can offer a one-click "add to schema" for those, reusing the source classification (detected, declared, both) the test panel shows today.

**Saving** goes through the existing create-version API (`POST .../versions`), the same call I've been using to set up test artifacts while verifying my PRs. Draft-state handling follows whatever the artifact's draft workflow already does; the editor doesn't invent its own persistence.

## 6. Subsystem B: Live preview

**What it is.** The rendered output updates automatically when the template body or variable values change, replacing the click-Render-wait loop.

### Approach options

**Option 1: Render client-side in the browser with a handlebars library.** Instant feedback, no server load. The problem is semantic drift: rendering actually happens in the backend's `PromptRenderingService`, which has its own supported subset (`{{#if}}`, `{{#unless}}`, `{{else}}` support landed recently in #9498, and the variable regex deliberately excludes dotted paths to match the backend). A client-side library would render things the backend rejects and vice versa. A preview that lies about what the real render will do is worse than a slow preview.

**Option 2: Debounced server render.** Reuse the existing render endpoint, fire it automatically 300 to 500 ms after the user stops typing. Output is exactly what the backend produces, semantics can never drift, and validation errors come back through the same response shape the panel already displays. Cost is a network round trip per pause, which for a text-in text-out endpoint is small.

**Option 3: Hybrid.** Client-side for keystroke-level feedback with a server render trailing behind. Best latency, but it needs Option 1's client renderer anyway, so it inherits the drift problem plus double the code.

**Choice: debounced server render.** The single-source-of-truth argument decides it. The supporting machinery already exists: `usePromptTemplateTestPanelState` already carries a request-id guard and a version-identity guard so stale responses get dropped. Live preview is essentially "call `doRender` from a debounced effect instead of a button," with the existing guards preventing out-of-order responses from flashing wrong output. I'd add a visible "previewing as of..." indicator and a pause toggle, because auto-fire on every pause is wrong for someone deliberately composing a large input.

**Unsaved-template preview.** One real wrinkle: the render endpoint renders a stored version, but the editor holds an unsaved draft. Two ways out. If the backend's content-based render path (or a dry-run render accepting inline content) exists or is cheap to add, use that. Otherwise the preview renders the last saved draft version and marks the preview stale while unsaved edits exist. I'd start with the second (pure UI) and file the inline-render request as a backend issue, per the boundary rule in section 4.

## 7. Subsystem C: Saved scenarios

**What it is.** Name and save a set of variable values as a scenario, list saved scenarios for the current artifact, load one with a click, delete stale ones. Scenarios are the standing test inputs you re-run every time the template changes.

### Storage options

**Option 1: localStorage.** Scenarios are small JSON blobs (a name plus a values map). Keyed by `groupId/artifactId` so scenarios follow the artifact across versions, which is the whole point: the same inputs replayed against evolving templates. Zero backend changes, works offline, ships fast.

**Option 2: Backend storage.** Real persistence, shared across machines and teammates. But it means a new endpoint, storage schema decisions, and touching all four storage variants, which per the project's own contribution rules means the SQL, KafkaSQL, and MSSQL test matrix. That's a scope doubling for the mentorship, exactly what section 4's boundary rule exists to prevent.

**Option 3: URL-encoded scenarios.** Nice for sharing a single case as a link, but multi-scenario management doesn't fit in a URL, and long object values blow past practical URL lengths.

**Choice: localStorage first, with JSON export/import.** Export/import covers the sharing gap cheaply: a scenario file a teammate can import is 90% of the value of backend storage at 5% of the cost. If the mentors want server-side scenarios later, the storage shape is already defined and the migration is mechanical; I'd file that as a separate backend issue rather than absorb it into the playground scope. The honest limitation to state up front: localStorage is per-browser, and clearing site data loses scenarios that were never exported.

**One design rule:** loading a scenario populates both `values` and the `rawTexts` buffer from #9643, going through the same `initialObjectText` path as declared defaults, so object values round-trip exactly and never get reformatted on load. I'm mentioning this because it's the kind of consistency detail this panel has historically gotten wrong, and I've fixed enough of those cases to design for it from the start.

## 8. Subsystem D: Version diff

**What it is.** Pick two versions of the same artifact and a scenario, render both with the same inputs, and see the outputs side by side with differences highlighted.

### What to diff

**Option 1: Diff the rendered outputs.** This answers the question users actually have: "what changed in what my users will see?" A template refactor that produces identical output shows as no diff, which is precisely the signal you want after a cleanup.

**Option 2: Diff the template bodies.** Useful, but it's source diffing, and the Content tab plus artifact comparison already cover source-level changes reasonably. It also can't tell you whether a body change actually altered the output for your inputs.

**Option 3: Diff the variables schemas.** Worth surfacing as a small summary line (added, removed, retyped variables between the versions) because a removed variable explains why a scenario renders differently. But it's a complement, not the main event.

**Choice: rendered-output diff as the core, with a schema-change summary line above it.** Implementation is two render calls, one per version, fired in parallel with the same scenario values, then a client-side text diff of the two outputs. No batch endpoint needed for two calls. For the diff display, two existing assets in the app make this cheap: there's a `DiffView` component under `app/components/common` I'd look at reusing or extending first, and Monaco (already chosen for the editor) ships a built-in side-by-side DiffEditor as a fallback that costs nothing extra in the bundle.

**Edge cases I'd handle explicitly:** a variable that exists in v3's schema but not v1's (render v1 with the extra value present, backend treats unknowns per its normal rules, and the schema summary line explains the mismatch), a version that fails to render (show the validation errors on that side instead of a diff), and diffing across a schema change that retyped a variable (scenario value may be invalid for one side; show that side's validation errors rather than silently coercing).

## 9. Milestones (Sep 7 to Nov 27, 12 weeks)

**Weeks 1 and 2: alignment and groundwork.** Agree scope and UX direction with Carles and Eric before writing feature code: where Edit mode lives on the version page, what the draft-version flow should be, and which of the four subsystems they'd reorder or cut. Set up the full dev loop (snapshot backend, dev server, a library of test templates covering every variable type) and land one small warm-up fix in the area to make sure review cadence works from week one. Deliverable: an agreed scope document and a merged warm-up PR.

**Weeks 3 to 5: interactive editor.** Template body editor first (Monaco with the handlebars token language), then the variables form editor with the reconciliation-driven "add detected variable to schema" helper, then create-draft-version wiring. Three PRs, roughly one per week, each usable on its own. Deliverable: you can author and save a template end to end in the browser.

**Weeks 6 and 7: live preview.** Debounced render loop on top of the existing stale-response guards, preview-stale marker for unsaved edits, pause toggle, validation errors surfaced inline as you type. Deliverable: the edit-render loop is continuous, no Render clicks needed.

**Week 8: saved scenarios.** localStorage store keyed by artifact, save/load/delete UI in the test panel, JSON export and import. This lands mid-program on purpose: it's the smallest subsystem, it de-risks the midterm evaluation, and it unblocks the diff work. Deliverable: named scenarios survive reloads and can be shared as files.

**Weeks 9 and 10: version diff.** Version picker, parallel renders of both versions with one scenario, output diff view (existing DiffView component first, Monaco DiffEditor as fallback), schema-change summary line, per-side validation error handling. Deliverable: pick two versions and a scenario, see exactly what changed.

**Week 11: hardening and docs.** Accessibility pass (the area has had aria-label gaps before, #9114 fixed a batch), empty and error states, unit tests topped up wherever review found gaps, and user-facing docs for the playground.

**Week 12: buffer and wrap-up.** Slack for anything that slipped, a recorded or written walkthrough of the playground, and final evaluation material. If nothing slipped, this week starts the backend follow-up issues (inline render, server-side scenarios) as a post-mentorship roadmap.

Throughout: every PR small and reviewable, DCO signed, verified live in the browser before push, and rebased promptly when the area moves upstream. That last one is not hypothetical: #8974 landed mid-flight during my #9499 and forced a rebase, so the plan assumes the prompt template area keeps moving and budgets for it.

## 10. Anticipated difficulties

**Previewing unsaved drafts.** The render endpoint renders stored versions. Until an inline-content render exists on the backend, live preview of unsaved edits renders the last saved draft with a stale marker. It's the honest MVP, but it's the piece most likely to generate mentor discussion, so I've flagged it early instead of discovering it in week 6.

**Schema evolution in diffs.** Comparing versions whose variable schemas disagree has real corner cases (removed variables, retyped variables). The design handles them with per-side validation errors and a schema summary, but I expect iteration here once real templates hit it.

**Monaco custom language edge cases.** The viewer's tokenizer handles comments, triple-stash, and inverse sections; the Monaco language definition has to match it exactly or the editor and viewer will highlight the same template differently. The tokenizer's unit tests become the shared spec for both.

**No component test harness.** The ui-app has no React Testing Library setup, so testing today means extracting logic into pure helpers (the pattern all my merged PRs used). That works, but an editor is interaction-heavy, and week 3 is where I'd raise adding RTL with the mentors, since Paolo already flagged the gap in a review of mine.

**The area is moving.** Prompt template UI PRs from other contributors land weekly. The mitigation is the same discipline as the milestone plan: small PRs, fast rebases, and never letting a branch age more than a few days.

## 11. Conclusion

The backend investment in prompt templates is already made: render endpoint, validation, versioning, constraint schema. What's missing is the authoring loop in the UI, and that gap is exactly the size of a focused mentorship. I've spent the past month fixing bugs inside the components this project will grow from, six of those fixes are merged and a seventh is in review, so week one starts from working knowledge of the code, the review process, and the mentors' standards rather than from zero. The plan above ships something usable at every milestone and leaves the registry with a playground its prompt template story has been implying all along.

---

### Related contributions

| PR | Status | What |
|---|---|---|
| [#8766](https://github.com/Apicurio/apicurio-registry/pull/8766) | Merged | Sync test panel state when variables load asynchronously |
| [#8817](https://github.com/Apicurio/apicurio-registry/pull/8817) | Merged | Avoid duplicate label on boolean prompt variables |
| [#8942](https://github.com/Apicurio/apicurio-registry/pull/8942) | Merged | Render object/array variable defaults as JSON in the Variables table |
| [#9226](https://github.com/Apicurio/apicurio-registry/pull/9226) | Merged | Include all artifact types in the fallback list |
| [#9320](https://github.com/Apicurio/apicurio-registry/pull/9320) | Merged | Render MCP tool tables with PatternFly Table components |
| [#9499](https://github.com/Apicurio/apicurio-registry/pull/9499) | Merged | Display numeric minimum/maximum range in the Variables table |
| [#9643](https://github.com/Apicurio/apicurio-registry/pull/9643) | In review | Preserve raw JSON input in the prompt template test panel |
