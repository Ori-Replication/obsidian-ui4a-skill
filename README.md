# obsidian-ui4a-skill

The companion **genui-builder** skill that teaches an agent to author UI4A
widgets for [obsidian-ui4a-renderer](https://github.com/Ori-Replication/obsidian-ui4a-renderer)
— the Obsidian plugin that renders `​```ui4a` fenced codeblocks as live React
components.

## What it does

When the agent is asked for an interactive/visual component inside a note
(comparison table, scholar card, form, chart, stepper, dashboard…), this skill
guides it to emit a self-contained TSX module in a `​```ui4a` codeblock using the
`$macaron/ui` component registry. The renderer plugin compiles and mounts it.

- `SKILL.md` — the authoring spec: module shape, allowed imports, the
  `sendUserMessage`→callout bridge, `__ui4a_theme` dark-mode pattern, surface
  selection, layout/styling rules, validation, and UI-internal `[[wikilinks]]`.
- `references/components.md` — the full 118-component catalog with props.

## Install

Copy this folder (or symlink it) into your Claude Code skills directory:

```
<project>/.claude/skills/genui-builder/
~/.claude/skills/genui-builder/
```

Then an agent in that scope can build UI4A widgets.

## Example

````markdown
```ui4a
import { useState } from "react";
import { Stack, Card, Button, Badge } from "$macaron/ui";
import { sendUserMessage } from "$macaron/chat";

export default function App() {
  const [n, setN] = useState(0);
  return (
    <Card>
      <Stack>
        <Badge>点击 {n} 次</Badge>
        <Button onClick={() => { setN(n + 1); sendUserMessage("计数到 " + (n + 1)); }}>+1</Button>
      </Stack>
    </Card>
  );
}
```
````

Clicking `+1` calls `sendUserMessage`, which the renderer bridges to a
`> [!user-intent]` callout on the active note.

## License

MIT. `references/components.md` documents components from the Macaron project
(MindLab Research); the authoring rules are adapted from macaron-artifacts'
`skills/genui-builder/`.
