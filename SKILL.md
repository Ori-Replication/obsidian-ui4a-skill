---
name: genui-builder
description: Build UI4A interactive widgets as TSX inside ```ui4a fenced codeblocks that the ui4a-renderer plugin mounts as live React components in Obsidian notes. Use when the user wants an interactive/visual component embedded in a note — a comparison table, a scholar/network summary card, a form, a chart, a stepper, a choice picker, a dashboard — anything richer than static prose.
---

# UI4A Widget Builder (Obsidian)

Use this skill to author **UI4A widgets**: self-contained TSX modules that render
as interactive React components inside Obsidian notes via the `ui4a-renderer`
plugin. Output goes into a fenced `` ```ui4a `` codeblock — the plugin compiles
and mounts it inline.

This is the **Obsidian** adaptation of Macaron's GenUI / UI4A protocol. The
component-native philosophy is unchanged (write code, import from a curated
registry, connect user actions through one primitive), but several web-harness
concepts are re-mapped to Obsidian's note-graph paradigm — read the differences
below before authoring.

## How output is consumed

Write the TSX module inside a fenced codeblock with language `ui4a`. The plugin
reads the raw TSX, transpiles it with sucrase, resolves its imports against
bundled modules, and mounts the default export as a React component in place of
the codeblock. No streaming, no MCP, no server.

````markdown
```ui4a
import { useState } from "react";
import { Stack, Card, CardHeader, CardTitle, Button, Text } from "$macaron/ui";
import { sendUserMessage } from "$macaron/chat";

export default function App() {
  const [n, setN] = useState(0);
  return (
    <Card>
      <CardHeader><CardTitle>计数器</CardTitle></CardHeader>
      <Stack>
        <Text>已点击 {n} 次</Text>
        <Button onClick={() => setN(n + 1)}>+1</Button>
      </Stack>
    </Card>
  );
}
```
````

## Module shape (mandatory)

- One complete TSX module per codeblock.
- `export default function App()` — the plugin mounts this default export.
- All helper components, arrays, and utilities live in the same file.
- Do **not** call `ReactDOM.createRoot` — the host mounts for you.
- No relative imports, no server-only packages, no `fs`/`fetch` of network data.
- Import each module once.

### Allowed imports (the full registry)

| Import | What it gives you |
|---|---|
| `react` | `useState`, `useEffect`, `useRef`, `useMemo`, `useCallback`, `useContext`, `useId`, `useLayoutEffect`, `Children`, `cloneElement`, `isValidElement`, `createContext` |
| `$macaron/ui` | Layout, text, controls, surfaces, lists, stats, media — 118 components (see `references/components.md`) |
| `$macaron/ui/charts` | `ChartContainer`, `ChartTooltip`, `ChartTooltipContent`, `AreaChart`/`Area`, `BarChart`/`Bar`, `LineChart`/`Line`, `PieChart`/`Pie`, `ComposedChart`, `CartesianGrid`, `XAxis`, `YAxis` (Recharts-backed) |
| `$macaron/chat` | `sendUserMessage` — the single interaction primitive (see below) |
| `lucide-react` | Icons: `import { CheckCircle2, ArrowRight, … } from "lucide-react"` |
| `motion/react` | `motion`, `AnimatePresence`, `MotionConfig`, `Transition` |

Any import not in this table throws at render time. See `references/components.md`
for the full per-component prop reference.

## Interaction: `sendUserMessage` → note callout

This is the key **Obsidian adaptation**. In the web harness, `sendUserMessage(prompt)`
injects a new user turn into the running assistant chat. Obsidian has no listening
assistant loop, so the plugin maps the same primitive onto the note graph:

**When a widget calls `sendUserMessage(prompt)`, the plugin appends the prompt
to the active note as a `[!user-intent]` callout.**

```markdown
> [!user-intent]
> Book the 3pm slot for Lin
```

This makes an interaction a **durable, linkable record** that doubles as context
for the next run. Authoring rules that follow from this:

- Write `prompt` as a **user intent in plain language** (what the user wants to
  happen), e.g. `sendUserMessage("为 AlphaFold 笔记添加'已读'标记")` — not a
  machine command, not JSON.
- Put everything the follow-up needs **into the prompt string** — there is no
  separate state channel. If the user picked "option B", say so explicitly:
  `sendUserMessage("选择了方案 B：使用 scGPT 进行注释")`.
- A widget with no user action (pure display) simply never calls it.
- Never `console.log` user-facing intent; route it through `sendUserMessage`.

## Interaction patterns

Map each common pattern to components + `sendUserMessage`:

- **Selection** (2+ options): render each option as a `Button`; on click call
  `sendUserMessage` with the chosen option described in words. Never "reply 1/2/3".
- **Form**: gather `Input`/`Select`/`Switch`/`Slider` in a `Card`; on submit call
  `sendUserMessage` with a sentence that folds in the field values.
- **Confirm** (destructive): show a diff/summary card, then Apply / Cancel
  buttons; Apply calls `sendUserMessage("确认：…")`.
- **Next step**: each actionable step is a `Button` calling `sendUserMessage`.
- **Pure exploration** (tabs, accordions, filters): drive with local `useState`
  only; no `sendUserMessage` needed.

## Layout & styling

- Use UnoCSS/Tailwind-v3 utility classes in `className`. The plugin runs an
  UnoCSS engine scoped to `.genui-root`, so all standard utilities work
  (`flex`, `gap-4`, `rounded-lg`, `text-sm`, `md:grid-cols-2`, …).
- Theme colors are shadcn HSL tokens mapped onto Obsidian's light/dark theme:
  `bg-background text-foreground`, `text-primary`, `bg-card`, `border-border`,
  `text-muted-foreground`, `bg-destructive`, etc. They adapt to dark mode.
- **Match the user's theme — this is mandatory, not optional.** The plugin
  exposes the live color scheme on `globalThis.__ui4a_theme` (`"dark"` or
  `"light"`). Read it once at the top of `App` and branch your palette on it.
  The default Obsidian theme for this user is **dark**; if you hard-code light
  colors (`bg-white`, `text-black`, `bg-blue-500`…) the widget will look like a
  bright daytime card floating in a dark note — always avoid that.

  Use this pattern at the top of every themed widget:
  ```tsx
  const theme = (globalThis as any).__ui4a_theme ?? "dark"; // "dark" | "light"
  const dark = theme === "dark";
  ```
  Then:
  - **Prefer the semantic tokens** (`bg-background`, `text-foreground`,
    `bg-card`, `border-border`, `text-muted-foreground`, `text-primary`,
    `bg-destructive`) — they auto-adapt to the theme, so no branching needed.
  - **When you need explicit colors, branch on `dark`.** In dark mode use
    translucent light-on-dark surfaces, e.g. `bg-white/5`, `border-white/10`,
    `text-white/90`; in light mode use `bg-black/[0.03]`, `border-black/[0.08]`.
    Never use opaque `bg-white`/`text-black` in dark mode.
  - Example: `className={dark ? "bg-emerald-500/15 text-emerald-300 border-emerald-500/30" : "bg-emerald-500/10 text-emerald-700 border-emerald-500/30"}`.
- Layout cap: 3 columns max at any breakpoint. Do **not** nest cards in cards.
- No full-page shells, fixed/sticky chrome, nav bars, or full-viewport heroes —
  widgets are embedded inside a note, not a standalone page.
- Restraint over decoration: avoid default purple-blue gradients and decorative
  glows. Prefer a muted, multi-hue palette.
- Stable keys from data IDs/slugs, never array indexes.

## Surface selection

Choose the smallest surface that fits — widgets live inside notes, so compact
embeds win over app-like flows.

- **hero** — one focused object: a scholar card, a single chart, an invitation,
  a coupon, a profile.
- **bento** — 3–5 peer widgets: a metric board, a settings group, a comparison
  summary, an itinerary.
- **compose** — editorial reading flow: a timeline, a comparison table, a
  pricing/receipt, a method walkthrough.
- **flow** — only when the user explicitly asks for an app/dashboard/builder/
  landing page. Avoid by default in notes.

## Validation & repair

The plugin surfaces compile/render errors inline (a red `<pre>` replaces the
widget). When a widget fails to render, check, in order:

1. **Default export** — must be `export default function App()`.
2. **Imports** — only the six allowed specifiers above. A stray
   `import _ from "foo"` throws "Cannot resolve import".
3. **Component names must match the catalog exactly.** `Element type is invalid …
   got: undefined` means you imported/used a component that doesn't exist (e.g.
   `TimelineDot` — it's `TimelineIndicator`; shadcn names like `TimelineDot`/
   `Dropdown` are NOT in this registry). Cross-check `references/components.md`
   before using an unfamiliar component. Only destructure names that appear in
   the catalog's import list.
3. **Hooks** — called at the top level of `App` (or custom components), never
   in loops/conditions, never after an early return.
4. **No side effects at module scope** — `window`/`document`/storage/timers
   belong inside event handlers or `useEffect`.
5. **Charts** — `ChartContainer` needs an explicit height:
   `className="h-44 min-h-44 w-full"`.
6. **Component props** — use documented props (see `references/components.md`);
   don't force-cast with `as any`.

After fixing, the widget re-renders on the next note re-render (toggle the note
or edit a line to trigger).

## Obsidian-specific guidance

- This knowledge base is an **AI for Biology graph** (学者/论文/公司/实验室…).
  Prefer widgets that summarize or compare graph entities: scholar profile
  cards, paper comparison tables, method timelines, citation charts.
- **UI-internal wikilinks are supported** via `<LinkText>` (import from
  `$macaron/ui`). It parses `[[target]]` and `[[target|alias]]` in a string into
  clickable links that open the target note in Obsidian. Use it to link to
  graph entities: `<LinkText>核心人物：[[Demis Hassabis]]、[[John Jumper]]</LinkText>`.
  It only parses string children — wrap the text segment, not elements.
  Raw `[[…]]` in plain `Text`/`Badge` content renders as literal text (not
  clickable); use `LinkText` when the link should be navigable.
- Data lives in the note or is provided inline; do **not** fetch network data.
- Match the note's language (this repo is primarily 中文) for labels.
