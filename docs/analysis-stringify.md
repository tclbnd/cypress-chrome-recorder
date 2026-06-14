# `CypressStringifyExtension` 深度解析

> 解析对象：`src/CypressStringifyExtension.ts`（辅以 `src/constants.ts`）
> 作用：把 Chrome DevTools **Recorder** 录制的用户流（`@puppeteer/replay` 的 `Schema.UserFlow`）转写成一份 Cypress 测试脚本文本。
> 本文所有结论均基于上述两份源码，行号引用形如 `文件:行号`。文中标注「推断」的部分是从代码推导出的运行时行为/潜在问题，源码本身并未显式声明。

---

## 0. 它在整条链路里的位置

`CypressStringifyExtension extends StringifyExtension`（`CypressStringifyExtension.ts:8`）。

它是 `@puppeteer/replay` 提供的「字符串化扩展」基类的子类。`@puppeteer/replay` 的 stringify 流程会按固定顺序回调扩展上的三个钩子：

1. `beforeAllSteps(out, flow)` —— 输出文件头部；
2. 对每个 step 调用一次 `stringifyStep(out, step, flow)` —— 输出该步对应的命令；
3. `afterAllSteps(out, flow)` —— 输出文件尾部。

`out` 是一个 `LineWriter`，负责逐行写出并维护缩进（`startBlock()` 增加一级缩进，`endBlock()` 退回一级）。本类自身**不直接管理缩进字符**，而是通过这两对调用让 `LineWriter` 生成层次结构。

> 注意：本文件内的三个工具函数 `formatAsJSLiteral`、`filterArrayByString`、`handleSelectors` 以及 `assertAllValidStepTypesAreHandled` 都是**模块级私有函数**（非类方法、未导出），仅在本文件内使用。

---

## 1. 整体职责与 `describe` / `it` 包裹结构

### 1.1 `beforeAllSteps`（`CypressStringifyExtension.ts:9-14`）

```ts
out.appendLine(`describe(${formatAsJSLiteral(flow.title)}, () => {`).startBlock();
out.appendLine(`it(${formatAsJSLiteral(`tests ${flow.title}`)}, () => {`).startBlock();
```

- 第一行写出 `describe("<flow.title>", () => {` 并 `startBlock()` 进入一层缩进；
- 第二行写出 `it("tests <flow.title>", () => {` 并再 `startBlock()` 进入第二层缩进；
- `describe` 的标题取自 `flow.title`；`it` 的标题是字符串模板 `` `tests ${flow.title}` ``，即固定前缀 `tests ` 加上同一个标题。
- 两个标题都经过 `formatAsJSLiteral` 处理（见 §5），因此标题里的引号/特殊字符会被安全转义。

### 1.2 `afterAllSteps`（`CypressStringifyExtension.ts:16-19`）

```ts
out.endBlock().appendLine('});'); // 关闭 it
out.endBlock().appendLine('});'); // 关闭 describe
```

- 两次 `endBlock().appendLine('});')`，先收掉 `it` 块、再收掉 `describe` 块，与 `beforeAllSteps` 里的两次 `startBlock()` 严格配对。

### 1.3 包裹效果

把每个 step 的输出夹在中间，最终骨架为：

```js
describe("<title>", () => {
  it("tests <title>", () => {
    // 每个 step 由 stringifyStep 产出的命令逐行写在这里
  });
});
```

**职责小结**：本类是一个「无状态的逐步翻译器」——头尾负责搭出 Cypress 的 `describe/it` 测试外壳，中间把每个录制步骤翻译成一条（或几条）Cypress 命令。它不做语义校验、不做去重、不维护跨步状态。

---

## 2. `stringifyStep` → `#appendStepType` 的 switch 分发

### 2.1 `stringifyStep`（`CypressStringifyExtension.ts:21-31`）

```ts
this.#appendStepType(out, step, flow);

if (step.assertedEvents) {
  // TODO: handle assertions
}
```

- 主体只做一件事：委派给私有方法 `#appendStepType` 完成实际翻译。
- 随后有一个 `if (step.assertedEvents)` 块，但**内部只有一句 `// TODO`，没有任何输出**。也就是说，「通用的断言处理」在这一层是空操作；真正落地的断言处理被放在了 `#appendClickStep` 内部（见 §2.3 与 §4），二者存在职责重叠且这里是死分支。

### 2.2 `#appendStepType` 的分发表（`CypressStringifyExtension.ts:33-56`）

一个对 `step.type` 的 `switch`，每个分支 `return` 到对应的私有方法。**没有 `default` 分支**——未命中的类型会静默地不产出任何内容。

| `step.type`（`StepType`） | 分发到的方法 | 产出的 Cypress 命令 | 定义行 |
|---|---|---|---|
| `Click` | `#appendClickStep` | `…​.click()` / 右键 `…​.rightclick()`（+ 可能的导航断言） | 70-95 |
| `DoubleClick` | `#appendDoubleClickStep` | `…​.dblclick()` | 97-111 |
| `Change` | `#appendChangeStep` | `…​.type(<value>)` | 58-68 |
| `SetViewport` | `#appendViewportStep` | `cy.viewport(<w>, <h>)` | 155-157 |
| `Scroll` | `#appendScrollStep` | 有 selector：`…​.scrollTo(x, y)`；无：`cy.scrollTo(x, y)` | 139-153 |
| `Navigate` | `#appendNavigationStep` | `cy.visit(<url>)` | 135-137 |
| `KeyDown` | `#appendKeyDownStep` | `cy.type("{<键名>}")`（仅受支持的特殊键） | 126-133 |
| `Hover` | `#appendHoverStep` | `…​.trigger("mouseover")` | 113-124 |

> `…` 表示由 `handleSelectors` 生成的 `cy.get("<selector>")` 前缀（见 §3）。

### 2.3 各 step 类型的逐一说明

**Click（`70-95`）**
- 取 `cySelector = handleSelectors(...)`；`hasRightClick = step.button && step.button === 'secondary'`。
- 有选择器时：右键 → `${cySelector}.rightclick();`，否则 → `${cySelector}.click();`。
- 没有选择器时：`console.log` 一条 Warning（文案引用 `step.selectors[0]`），**不产出命令**。
- 之后遍历 `step.assertedEvents`，**仅当** `event.type === 'navigation'` 时产出：
  `cy.location("href").should("eq", "${event.url}");`
  注意此处 `event.url` 是**裸字符串插值**进双引号，未经 `formatAsJSLiteral`（与其它地方不一致，见 §4）。

**DoubleClick（`97-111`）**
- 有选择器 → `${cySelector}.dblclick();`；无选择器 → `console.log` Warning（文案与 Click 相同，写的是 "click on"）。不处理 `assertedEvents`。

**Change（`58-68`）**
- 有选择器 → `${cySelector}.type(${formatAsJSLiteral(step.value)});`，把录入值翻译成 Cypress 的 `.type()`。
- **没有 `else` 分支**：无选择器时静默跳过，连 Warning 都没有。

**Hover（`113-124`）**
- 有选择器 → `${cySelector}.trigger("mouseover");`（Cypress 没有原生 hover，用触发 `mouseover` 事件模拟）。
- 同样**没有 `else`**：无选择器时静默跳过。

**KeyDown（`126-133`，依赖 `constants.ts`）**
```ts
const pressedKey = step.key.toLowerCase() as SupportedRecorderKeysKeys;
if (pressedKey in supportedRecorderKeys) {
  const keyValue = supportedRecorderKeys[pressedKey];
  out.appendLine(`cy.type(${formatAsJSLiteral(`{${keyValue}}`)});`);
}
```
- 把按键名小写后，在 `supportedRecorderKeys`（`constants.ts:56-69`）里查映射，命中则产出 `cy.type("{<keyValue>}")`——即 Cypress 的特殊键语法（如 `{enter}`、`{esc}`）。
- 映射关系（DevTools 键名 → Cypress 键 token）：
  `backspace→backspace`、`enter→enter`、`arrowUp→upArrow`、`arrowDown→downArrow`、`arrowLeft→leftArrow`、`arrowRight→rightArrow`、`escape→esc`、`pageUp→pageUp`、`pageDown→pageDown`、`end→end`、`home→home`、`insert→insert`。
- 未在表内的键 → 静默丢弃（无 `else`）。
- 该命令是**裸 `cy.type`**，没有链在 `cy.get(...)` 之后——录制步骤原本的选择器上下文在这里丢失了（推断：实际作用目标取决于 Cypress 当时的焦点元素）。
- **潜在缺陷（推断）**：`step.key` 来自 KeyboardEvent，通常是 `"ArrowUp"`、`"PageUp"` 这类**驼峰/大写**形式；`.toLowerCase()` 会得到 `"arrowup"`、`"pageup"`，而 `supportedRecorderKeys` 的键名是**驼峰** `arrowUp`、`pageUp`。因此 `"arrowup" in supportedRecorderKeys` 为 `false`——方向键、PageUp/PageDown 实际会**匹配不上而被静默丢弃**；只有全小写即可匹配的键（`enter`、`backspace`、`escape`、`home`、`end`、`insert`）能正常工作。

**Navigate（`135-137`）**
- 直接 `cy.visit(${formatAsJSLiteral(step.url)});`，不涉及选择器。

**Scroll（`139-153`）**
- 通过 `'selectors' in step` 区分：
  - 有 `selectors` → `${handleSelectors(step.selectors, flow)}.scrollTo(${step.x}, ${step.y});`（在元素上滚动）；
  - 否则 → `cy.scrollTo(${step.x}, ${step.y});`（窗口滚动）。
- `x` / `y` 为**裸数值插值**（非字符串，无需 `formatAsJSLiteral`）。

**SetViewport（`155-157`）**
- `cy.viewport(${step.width}, ${step.height});`，把录制视口尺寸翻译为 Cypress 的 `cy.viewport`，不涉及选择器。

---

## 3. `handleSelectors` 的选择器策略

### 3.1 `filterArrayByString`（`164-170`）

```ts
selectors.filter((selector) =>
  value === 'aria/'
    ? !selector[0].includes(value)
    : selector[0].includes(value)
);
```

- 对 `'aria/'` 这个字面量做了**特判取反**：当 `value === 'aria/'` 时，保留**不包含** `aria/` 的项（即剔除 aria 选择器）；对其它任何 `value`，保留**包含**该子串的项。
- 判断依据是每个 `selector` 元组的**第一个字符串** `selector[0]`（`Schema.Selector` 是 `string[]`）。

### 3.2 `handleSelectors`（`172-192`）

策略分三步：

1. **剔除 aria 选择器**（`177`）：
   `const nonAriaSelectors = filterArrayByString(selectors, 'aria/');`
   注释明确写着 "Remove Aria selectors in favor of DOM selectors"——优先用 DOM 选择器而非无障碍（aria）选择器。

2. **优先用户指定属性**（`181-186`）：
   若 `flow?.selectorAttribute` 存在，则在 `nonAriaSelectors` 上再过滤出**包含该属性串**的选择器：
   `preferredSelector = filterArrayByString(nonAriaSelectors, flow.selectorAttribute);`

3. **决定最终选择器并包裹 `cy.get`**（`187-191`）：
   - 若 `preferredSelector && preferredSelector[0]` 命中 → `return cy.get(<preferredSelector[0][0]>)`；
   - 否则**回退到第一个非 aria 选择器** → `return cy.get(<nonAriaSelectors[0][0]>)`。
   - 两处都用 `formatAsJSLiteral` 包裹选择器字符串，并取 `[0][0]`（即所选选择器组的第一个字符串）。

**策略小结**：aria 选择器永远被排除 → 若配置了 `selectorAttribute` 则优先用带该属性的选择器 → 否则退回首个非 aria 选择器，最后统一用 `cy.get("…")` 包裹。

---

## 4. 边界与缺口

1. **`assertedEvents` 仅在 Click 中、且仅处理 `navigation`**
   - `stringifyStep`（`28-30`）里的通用 `assertedEvents` 分支是空 `// TODO`，不产出任何东西。
   - 真正的断言只在 `#appendClickStep`（`88-94`）里，且只匹配 `event.type === 'navigation'`，产出 `cy.location("href").should("eq", …)`。
   - 后果：**非 Click 步骤携带的 assertedEvents 全部被忽略**；Click 步骤里非 `navigation` 类型的断言也被忽略。

2. **导航断言的 URL 未转义（与其它处不一致）**
   - `cy.location("href").should("eq", "${event.url}");`（`91`）用裸插值把 URL 塞进双引号，**没有走 `formatAsJSLiteral`**。
   - 对照 `cy.visit`（`136`）对 `step.url` 是用 `formatAsJSLiteral` 的。因此若 `event.url` 含双引号/反斜杠，会破坏生成代码的字符串字面量（推断）。

3. **无可用选择器时只 `console` 告警，且该告警基本不可达**
   - Click / DoubleClick 在 `cySelector` 为假时走 `console.log` Warning（`83-85`、`107-109`）；Change / Hover 连告警都没有（静默跳过）。
   - 但 `handleSelectors`（§3.2）的实际实现里，两个分支**总是返回一个 `cy.get(...)` 字符串**，并不会返回假值；其声明的 `string | undefined` 返回类型中的 `undefined` 实际从未产生。
   - 推断：当某步的选择器**只有 aria 选择器**时，`nonAriaSelectors` 为空数组，`nonAriaSelectors[0]` 是 `undefined`，`nonAriaSelectors[0][0]`（`190`）会**抛出 TypeError**，而不是优雅地返回假值触发 Warning。也就是说这些 `else { console.log(...) }` 分支更像是「不可达的防御代码」，真正的空选择器场景会先崩溃。

4. **`assertAllValidStepTypesAreHandled` 定义了却从未被调用（确认为死代码）**
   - 它定义在 `194-198`，会 `console.log` 一条「Cypress 暂不支持迁移此类型 step」的 Warning。
   - 全仓检索其名字**只有定义处这一次出现**，没有任何调用点。
   - 与之呼应的是：`#appendStepType` 的 `switch`（`38-55`）**没有 `default` 分支**。因此遇到不在白名单里的 step 类型时，既不会产出命令、**也不会触发本该提示的 Warning**——该提示函数完全没接线，未被使用。

5. **KeyDown 的若干局限**（详见 §2.3）
   - 仅支持白名单内的特殊键；`.toLowerCase()` 与驼峰键名不匹配，导致方向键、PageUp/PageDown 实际会被静默丢弃（推断）；产出的是裸 `cy.type`，丢失了元素选择器上下文。

6. **整体无状态、无去重、无语义校验**：逐步直译，不合并相邻步骤，不校验生成脚本的可运行性。

---

## 5. `formatAsJSLiteral` 的转义作用

```ts
function formatAsJSLiteral(value: string) {
  return JSON.stringify(value);
}
```
（`160-162`）

- 借助 `JSON.stringify` 把一个字符串包装成**安全的 JS 字符串字面量**：自动加上双引号，并转义内部的双引号、反斜杠、换行、制表符等特殊字符。
- 用途遍布全文件：`describe`/`it` 标题（`10`、`12`）、`Change` 的输入值（`66`）、`KeyDown` 的 `{<key>}` token（`131`）、`Navigate` 的 URL（`136`）、以及 `handleSelectors` 里所有选择器字符串（`188`、`190`）。
- 价值：保证用户录制内容（标题、输入值、URL、选择器）即便包含引号或特殊字符，也能安全地嵌入生成的 Cypress 代码而不破坏语法。
- 反例（缺口）：导航断言里的 `event.url`（`91`）**没有**用它，是本文件转义策略中的一处不一致（见 §4 第 2 点）。

---

## 附录 A：方法 / 函数 行号索引

| 名称 | 类型 | 行号 |
|---|---|---|
| `beforeAllSteps` | 类方法 | 9-14 |
| `afterAllSteps` | 类方法 | 16-19 |
| `stringifyStep` | 类方法 | 21-31 |
| `#appendStepType` | 私有方法（switch 分发） | 33-56 |
| `#appendChangeStep` | 私有方法 | 58-68 |
| `#appendClickStep` | 私有方法 | 70-95 |
| `#appendDoubleClickStep` | 私有方法 | 97-111 |
| `#appendHoverStep` | 私有方法 | 113-124 |
| `#appendKeyDownStep` | 私有方法 | 126-133 |
| `#appendNavigationStep` | 私有方法 | 135-137 |
| `#appendScrollStep` | 私有方法 | 139-153 |
| `#appendViewportStep` | 私有方法 | 155-157 |
| `formatAsJSLiteral` | 模块函数 | 160-162 |
| `filterArrayByString` | 模块函数 | 164-170 |
| `handleSelectors` | 模块函数 | 172-192 |
| `assertAllValidStepTypesAreHandled` | 模块函数（**未被调用**） | 194-198 |

依赖常量（`src/constants.ts`）：`supportedRecorderKeys`（56-69）、`SupportedRecorderKeysKeys`（24-36）。
