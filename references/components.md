# UI4A 组件目录（`$macaron/ui`）

这是 `ui4a-renderer` 插件中可用的全部组件及关键 props。所有组件都通过
`import { … } from "$macaron/ui"` 引入。所有组件都接受 `className`（UnoCSS/Tailwind-v3
工具类）以覆盖默认样式。

## 布局

### `Stack` — 垂直排列
`<Stack gap="lg" padding={4} className="…">` — `gap`：`"none"|"xs"|"sm"|"md"|"lg"|"xl"` 或数字 0–6（映射到 gap-0…gap-6）；`padding`：数字 0–6（p-0…p-6）。

### `Row` — 水平排列
`<Row gap="md" align="start" justify="start" wrap={false}>` — `align`：`"start"|"center"|"end"|"stretch"|"baseline"`；`justify`：`"start"|"center"|"end"|"between"|"around"|"evenly"`；`wrap`：布尔。

### `Grid` — 网格
`<Grid cols={2} gap="md">` 或 `<Grid columns={{ base: 1, md: 2, xl: 3 }} gap="md">` — `cols`/`columns`：1–4 或响应式对象 `{ base?, sm?, md?, lg?, xl? }`；最多 3 列（知识库场景）。

### `TwoColumnGrid` — 简单两列
`<TwoColumnGrid>{…}</TwoColumnGrid>` — 移动单列、桌面双列。

### `Card` 系列 — 卡片容器（shadcn/Radix）
- `Card` — 根容器。
- `CardHeader` — 头部（默认 `flex flex-col space-y-1.5 p-6`）。
- `CardTitle` — 标题 `<h3>`。
- `CardDescription` — 描述文字。
- `CardContent` — 主体。
- `CardFooter` — 底部。
不要在 Card 内嵌套 Card。

### `Surface` — 带标题的整屏外壳
`<Surface kicker="机构" title="…" description="…" actions={…}>{…}</Surface>` —
`kicker`（上方小标签）、`title`、`description`、`actions`（右上角）、`children`。

### `Field` — 表单字段
`<Field label="名称" hint="可选">{…单个控件…}</Field>` — `label`、`hint`、`children`。

### `Separator` — 分隔线

## 文本

### `Text` — 语义文本
`<Text tone="muted" size="sm" weight="bold">…</Text>` —
`tone`/`color`：`"default"|"muted"|"accent"`；`size`：`"xs"|"sm"|"md"|"lg"|"xl"`（默认 `md`）；`weight`：`"normal"|"medium"|"semibold"|"bold"`。

### `LinkText` — 解析双向链接（Obsidian 扩展）
`<LinkText>核心人物：[[Demis Hassabis]]、[[John Jumper]]</LinkText>` —
把字符串里的 `[[target]]` 和 `[[target|别名]]` 渲染成可点击链接，点击在 Obsidian 中打开目标笔记。
**仅作用于字符串子节点**：要把链接放进 `Text`/`Badge` 里时，用 `LinkText` 包裹该段文字，或直接把含链接的字符串作为 `LinkText` 的 children。
别名形式：`<LinkText>详见 [[AlphaFold|AF2 论文]]</LinkText>`（显示"AF2 论文"，打开 AlphaFold）。

### 动效文本（装饰类，谨慎使用）
- `TextShimmer` — `{ children: string; as?: ElementType; className?; duration?=2; spread?=2 }`
- `TextMorph` — `{ children: string; as?; className?; style?; transition?: {duration?, delay?} }`
- `TextLoop` — `{ children; className?; interval?=2; transition?; variants?; onIndexChange?; trigger?=true; mode?: "sync"|"popLayout"|"wait" }` 轮播文本。
- `SpinningText` — `{ children: string; duration?=10; radius?=5; fontSize?=1; reverse?=false }` 圆周排列旋转文字。

## 控件（shadcn/Radix）

### `Button`
`<Button variant="default" size="default" disabled={false} onClick={…}>…</Button>` —
`variant`：`"default"|"destructive"|"outline"|"secondary"|"ghost"|"link"`；
`size`：`"default"|"sm"|"lg"|"icon"`；标准 `onClick`/`disabled`/`type`。

### `Badge`
`<Badge variant="outline">…</Badge>` — `variant`：`"default"|"secondary"|"destructive"|"outline"`。

### `Input` / `Textarea` / `Label`
- `Input` — `<Input value={…} onChange={e => …} placeholder="…" />`
- `Textarea` — 同上。
- `Label` — `<Label htmlFor="…">…</Label>`

### `Checkbox` / `Switch` / `Slider`
- `Checkbox` — `<Checkbox checked={…} onCheckedChange={…} />`（Radix，`checked: boolean`）。
- `Switch` — `<Switch checked={…} onCheckedChange={…} />`
- `Slider` — `<Slider value={[…]} onValueChange={(v)=>…} min={0} max={100} step={1} />`

### `Select` 系列
`Select`、`SelectTrigger`、`SelectValue`、`SelectContent`、`SelectItem`、`SelectGroup`、`SelectLabel`、`SelectSeparator`。
```tsx
<Select value={v} onValueChange={setV}>
  <SelectTrigger><SelectValue placeholder="选择…" /></SelectTrigger>
  <SelectContent>
    <SelectItem value="a">A</SelectItem>
    <SelectItem value="b">B</SelectItem>
  </SelectContent>
</Select>
```

### `RadioGroup` 系列
`RadioGroup`、`RadioGroupItem` — `<RadioGroup value={v} onValueChange={setV}><RadioGroupItem value="a" id="a" /></RadioGroup>`。

### `InputOTP` 系列
`InputOTP`、`InputOTPGroup`、`InputOTPSlot`、`InputOTPSeparator` — 验证码输入。常量 `REGEXP_ONLY_DIGITS`、`REGEXP_ONLY_CHARS`、`REGEXP_ONLY_DIGITS_AND_CHARS`。

### `Calendar` / `CalendarDayButton`
基于 `react-day-picker`：`<Calendar mode="single" selected={date} onSelect={setDate} />`。

## 浮层 / 表面

### `Accordion` 系列
`Accordion`、`AccordionItem`、`AccordionTrigger`、`AccordionContent` —
`<Accordion type="single" collapsible><AccordionItem value="1"><AccordionTrigger>…</AccordionTrigger><AccordionContent>…</AccordionContent></AccordionItem></Accordion>`。

### `Tabs` 系列
`Tabs`、`TabsList`、`TabsTrigger`、`TabsContent` —
`<Tabs value={t} onValueChange={setT}><TabsList><TabsTrigger value="a">A</TabsTrigger></TabsList><TabsContent value="a">…</TabsContent></Tabs>`。

### `Popover` 系列
`Popover`、`PopoverTrigger`、`PopoverContent`、`PopoverAnchor`、`PopoverTitle`、`PopoverHeader`、`PopoverDescription`。

### `Disclosure` 系列（自定义，带动画）
`Disclosure`、`DisclosureTrigger`、`DisclosureContent` —
`<Disclosure open={o} onOpenChange={setO}><DisclosureTrigger>展开</DisclosureTrigger><DisclosureContent>…</DisclosureContent></Disclosure>`。

### `MorphingDialog` 系列（自定义变形对话框）
`MorphingDialog`、`MorphingDialogTrigger`、`MorphingDialogContent`、`MorphingDialogContainer`、
`MorphingDialogTitle`、`MorphingDialogSubtitle`、`MorphingDialogDescription`、`MorphingDialogImage`、`MorphingDialogClose`。

## 数据 / 列表

### `Table` 系列（shadcn）
`Table`、`TableHeader`、`TableBody`、`TableRow`、`TableCell`、`TableHead`、`TableFooter`、`TableCaption`。
```tsx
<Table>
  <TableHeader><TableRow><TableHead>姓名</TableHead></TableRow></TableHeader>
  <TableBody>{rows.map(r => <TableRow key={r.id}><TableCell>{r.name}</TableCell></TableRow>)}</TableBody>
</Table>
```

### `Carousel` 系列
`Carousel`、`CarouselContent`、`CarouselItem`、`CarouselNext`、`CarouselPrevious`（基于 embla）。

### `Timeline` 系列
`Timeline`、`TimelineItem`、`TimelineHeader`、`TimelineSeparator`、`TimelineIndicator`、`TimelineContent`、`TimelineTitle`、`TimelineDate` —
适合按时间线呈现学者履历、论文演进等。

- **`TimelineItem` 必须传 `step`（数字）**，否则该节点状态无法计算。
- 圆点节点是 `TimelineIndicator`，**不是** `TimelineDot`（不存在）。
- `TimelineIndicator` 和 `TimelineSeparator` 必须放在 `TimelineItem` 内部。
- 结构示例：
```tsx
<Timeline defaultValue={WORKS.length}>
  {WORKS.map((w, i) => (
    <TimelineItem key={w.id} step={i + 1}>
      <TimelineHeader>
        <TimelineDate>{w.year}</TimelineDate>
        <TimelineTitle>{w.name}</TimelineTitle>
      </TimelineHeader>
      <TimelineSeparator>
        <TimelineIndicator className="bg-primary" />
      </TimelineSeparator>
      <TimelineContent>{w.detail}</TimelineContent>
    </TimelineItem>
  ))}
</Timeline>
```

### `Sortable` 系列（拖拽排序）
`Sortable`、`SortableItem`、`SortableItemHandle`、`SortableOverlay`（基于 @dnd-kit）。Obsidian 场景少用。

## 统计 / 数字

### `StatGrid` / `Stat`
`<StatGrid><Stat label="论文" value="42" tone="default" /><Stat label="引用" value="1.2k" tone="accent" /></StatGrid>` —
`Stat`：`{ label: string; value: string; tone?: "default"|"accent"|"muted" }`。

### `NumberFlow` — 动画计数器
`<NumberFlow value={n} prefix="$" suffix="k" />` — `props: ComponentProps<typeof NumberFlowBase>`。常量 `numberFlowContinuous`。

### `PillRow` — 元数据标签行
`<PillRow items={["Transformer","蛋白质","2021"]} />` — `{ items: string[] }`。

### `FeatureCard`
`<FeatureCard title="…" description="…" badges={["…"]} actionLabel="…" />` —
`{ title: string; description?; badges: string[]; actionLabel? }`。

### `SelectionGrid` — 选择网格
`<SelectionGrid items={[{label:"A", value:"a"}, …]} columns={2} defaultValue="a" />` —
`items: { label: ReactNode; value: string }[]`。

### `TickSlider`
`<TickSlider value={0} min={0} max={100} step={1} />` — 带刻度的滑块（仅展示）。

## 媒体 / 装饰

### `Avatar` 系列
`Avatar`、`AvatarImage`、`AvatarFallback`、`AvatarBadge`、`AvatarGroup`、`AvatarGroupCount` —
`<Avatar><AvatarImage src={…} /><AvatarFallback>JD</AvatarFallback></Avatar>`。

### 动效/装饰（谨慎使用）
- `Tilt` — 鼠标悬停倾斜：`{ children; rotationFactor?=15; isReverse?=false; springOptions? }`。
- `GlowEffect` — 辉光：`{ colors?: string[]; mode?: "rotate"|"pulse"|"breathe"|"colorShift"|"flowHorizontal"|"static"; blur?; scale?=1; duration?=5 }`。
- `ProgressiveBlur` — 渐变模糊：`{ direction?: "top"|"right"|"bottom"|"left"; blurLayers?=8; blurIntensity?=0.25 }`。
- `ToolbarDynamic` — 动态搜索/工具栏：`{ placeholder?="Search notes"; defaultOpen?; open?; onOpenChange?; collapsedWidth?=98; expandedWidth?=300; compact?; expanded? }`。

### `motion` / `AnimatePresence`
从 `motion/react` 导入的动画原语：`<motion.div animate={{…}} transition={{…}} />`。

## 图表（`$macaron/ui/charts`）

```tsx
import { ChartContainer, ChartTooltip, ChartTooltipContent, type ChartConfig } from "$macaron/ui/charts";
import { Area, AreaChart, CartesianGrid, XAxis, YAxis } from "$macaron/ui/charts";
```

`ChartContainer` **必须**给稳定高度，否则 Recharts 会空白：`className="h-44 min-h-44 w-full"`。
`config` 把序列键映射到 label/颜色，供 tooltip/legend 使用。

可用：`ChartContainer`、`ChartTooltip`、`ChartTooltipContent`、`ChartLegend`、`ChartLegendContent`、
`AreaChart`/`Area`、`BarChart`/`Bar`、`LineChart`/`Line`、`PieChart`/`Pie`、`ComposedChart`、
`RadarChart`/`Radar`、`RadialBarChart`/`RadialBar`、`CartesianGrid`、`XAxis`、`YAxis`、
`PolarAngleAxis`、`PolarGrid`、`Label`、`LabelList`、`Sector`、`Legend`、`Tooltip`。

## 图标（`lucide-react`）
完整 lucide 图标集。例：`import { CheckCircle2, ArrowRight, FileText, Network, Microscope } from "lucide-react"`，
然后 `<CheckCircle2 className="w-4 h-4" />`。在 `Button`/`Row` 中作为子元素混合文字使用。

## 完整导出清单（118 个）
`Accordion` `AccordionContent` `AccordionItem` `AccordionTrigger` `AnimatePresence` `Avatar` `AvatarBadge`
`AvatarFallback` `AvatarGroup` `AvatarGroupCount` `AvatarImage` `Badge` `Button` `Calendar` `CalendarDayButton`
`Card` `CardContent` `CardDescription` `CardFooter` `CardHeader` `CardTitle` `Carousel` `CarouselContent`
`CarouselItem` `CarouselNext` `CarouselPrevious` `Checkbox` `Disclosure` `DisclosureContent` `DisclosureTrigger`
`FeatureCard` `Field` `FileUpload` `GlowEffect` `Grid` `Input` `InputOTP` `InputOTPGroup` `InputOTPSeparator`
`InputOTPSlot` `Label` `MorphingDialog` `MorphingDialogClose` `MorphingDialogContainer` `MorphingDialogContent`
`MorphingDialogDescription` `MorphingDialogImage` `MorphingDialogSubtitle` `MorphingDialogTitle`
`MorphingDialogTrigger` `NumberFlow` `PillRow` `Popover` `PopoverAnchor` `PopoverContent` `PopoverDescription`
`PopoverHeader` `PopoverTitle` `PopoverTrigger` `ProgressiveBlur` `RadioGroup` `RadioGroupItem` `Row`
`Select` `SelectContent` `SelectGroup` `SelectItem` `SelectLabel` `SelectSeparator` `SelectTrigger` `SelectValue`
`SelectionGrid` `Separator` `Slider` `Sortable` `SortableItem` `SortableItemHandle` `SortableOverlay`
`SpinningText` `Stack` `Stat` `StatGrid` `Surface` `Switch` `Table` `TableBody` `TableCaption` `TableCell`
`TableFooter` `TableHead` `TableHeader` `TableRow` `Tabs` `TabsContent` `TabsList` `TabsTrigger` `Text`
`TextLoop` `TextMorph` `TextShimmer` `Textarea` `TickSlider` `Tilt` `Timeline` `TimelineContent` `TimelineDate`
`TimelineHeader` `TimelineIndicator` `TimelineItem` `TimelineSeparator` `TimelineTitle` `ToolbarDynamic`
`TwoColumnGrid` `motion` `numberFlowContinuous`（常量）
