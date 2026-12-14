---
name: deep-fix
description: >
  Root-cause debugging for AI agent systems: trace recurring failures (prompt bloat, wrong tool selection, repeated patches) to the layer that should own the fix, and verify it with regression cases. Use this skill when facing badcases, repeated patches, prompt bloat, duplicated logic, routing failures, or architecture review. 当遇到 badcase、重复补丁、Prompt 膨胀、规则堆叠、路由失败、架构评审时使用。Trigger on: "how do I fix this case", "the prompt keeps getting longer", "we keep patching the same thing", "this agent keeps choosing the wrong tool", "should this be a rule or a model call", "is this worth abstracting", "our system is full of if/else" — 以及「这个 case 怎么修」「prompt 越来越长」「老是在打补丁」「这应该是规则还是模型判断」「值不值得抽象」「代码/流程越来越乱」。
---

# Deep Fix

机制层修复，*quick fix* 的对立面。不是更快修一个 case，而是用最简洁、最精准、最可复用的机制解决**一类**问题。

从具体失败提出共因假设，用证据决定修一个点还是改共享机制。

```
case → pattern → mechanism → reusable skill/module → evaluation loop
单点    共性      机制           可复用能力                  评测闭环
```

弱解法继续加补丁。强解法通过引入正确抽象，**减少**系统里散落的补丁。

---

## Step 0 — 先收集证据，再开口

先从现有材料回答四问：

1. 问题出现过几次、在哪些场景？
2. 处理逻辑分布在哪些入口或模块？
3. 如何客观判断修复成功？
4. 上次修改是否影响其他行为？

先查用户原话、实际回执、调用入口和已有修复记录。从同一任务的最后一个成功步骤追到第一个异常。对升级、异步或跨进程问题，核对本次任务实际用到的版本、配置或产物。缺观测点时标明推断和未知。

相似现象先分别解释。要合并为一类，指出共同失效的条件，以及哪条观察可以排除竞争解释。重复次数只决定排查优先级。若不同原因需要不同处置，分别修复；若证据只支持单点问题，局部修复即可。选择一个原失败样例和一个不应被改变的邻近样例验证。

> 有代码库的用户可以运行 `references/deep-fix-scan.py [path]` 补充量化证据。脚本只输出观测事实，不做判断——判断由使用本技能的 Agent 完成。

---

## Step 0.5 — 定位门控

先从现有需求和使用记录确定成功条件。没有能判定成败的判据时，先做能区分解释的最小可观测 eval，再改算法、规则或机制；不要把“感觉更好”当作成功。只有不同取舍会改变修法且无法从材料确定时，才请用户决定。缺运行证据时，先做能区分解释的最小检查。

涉及安全或权限边界时，先核对各入口是否执行同一授权语义和同一拒绝路径。证据不足、身份/权限不明确或校验失败时，保持 fail-closed：拒绝或要求明确授权，不以“先放行再补救”换取局部通过。这个约束不因抽象层级改变。

---

## Step 1 — 抑制补丁冲动

在提出任何以下动作前——加 if/else、加关键词、加正则、加一句 prompt、加一个分支——先命名风险：

> *「这可能只是 case 层症状，不是真正的问题边界。」*

---

## Step 2 — 归类失败模式

哪层失败了？

| 类型 | 信号 |
|---|---|
| **Semantic 语义** | 同一意图有多种表达，规则无法枚举完 |
| **Context 上下文** | 单独对话正常，多轮/跨会话失败 |
| **Routing 路由** | 工具/模式选错，或靠表层词命中 |
| **System boundary 系统边界** | 相同逻辑在多处出现；prompt 做了代码该做的事 |
| **Evaluation 评测** | 改了感觉好些，但没有客观判据 |

→ 需要精确归类：`references/patterns.md`（完整 A–G + 诊断问题 + 子类型）

### STOP 信号

同处三次修复失败，或规则开始堆叠时，进行架构审查：回看上次修复实际覆盖的入口和漏掉的条件。存在共享机制证据时再加载 `references/procedure.md`。

---

## Step 3 — 选抽象层级，输出判决

```
case fix        → 只修这个 case（慎用，需说明为何不升维）
pattern rule    → 狭窄、边界清晰、低风险的重复模式
mechanism       → 可复用流程：router / verifier / normalizer / context-builder
deep module     → 接口简单、内部能力强的代码/逻辑抽象
skill           → 面向 Agent 的可复用任务流程
harness         → 编排、状态、记忆、评测协调层
migration path  → 存量补丁系统的渐进迁移路径
```

推荐路径：`case → pattern → mechanism → skill/module → eval`

---

## 输出格式 / Output Format

**默认：对话模式。** 除非用户明确要完整方案，否则不用 7 个 section。

**对话模式**（默认）：

```
已确认的失败点与依据；仍可能的解释及区分办法。
选择的修复范围与原因。已获执行授权时继续修复，并报告原入口复测和邻近行为。
仅在确需用户决定时给出具体取舍。
```

**文档模式**（用户要完整方案时）：

```
## Direct Judgment    [case/rule/mechanism/module/skill/harness/migration]
## Problem Reframe    这不只是 X，是 Y 层问题
## Shared Root        共性根因
## Existing Capability Check
## Recommended Mechanism   Name / Input / Process / Output / Boundary
## Why Not a Patch
## Eval Plan          Positive / Negative / Boundary / Regression
## Final Verdict
```

---

## 分诊表 / Reference Map

| 症状 | 加载 |
|---|---|
| 多个 case，怀疑共因，需完整流程 | `references/procedure.md` |
| 根因不清，需精确归类 | `references/patterns.md` |
| 启发式 + 反模式 + 例子 | `references/heuristics.md` |
| 值不值得抽象，时机判断 | `references/abstraction-readiness.md` |
| Prompt 越来越长 | `references/prompt-decompose.md` |
| 存量系统已补丁化 | `references/patch-audit.md` |
| 有代码库，需量化证据（可选） | `references/deep-fix-scan.py` |

---

## 何时不用 / When NOT to Use

- 真正的一次性 edge case，无结构泛化信号
- 用户明确要 demo 临时补丁，且承认这是技术债
- 第一次出现，没有重复信号——先观察
- 纯审美/风格，无功能影响

**过早抽象本身也是 Deep Fix 反模式。**

---

## 三个基础思想

**大道至简** — 把复杂度放在正确层级。一个干净机制解决一类问题，外部接口简单，内部能力充足。简洁不是减少代码，是减少*不必要*的代码。

**抽象升维** — 修之前先追问：这些 case 是否共享用户场景、语义模式、流程瓶颈？系统里是否已有可复用能力？正确答案是规则、机制、模块、Skill，还是更深层重构？

**Karpathy 式 AI 工程观** — Prompt、Skill、Memory、Eval 都是程序的一部分。把重复推理外化为稳定资产。重复出现的机制，应该沉淀为可复用认知资产。

完整影响来源：`references/heuristics.md`

---

**最终原则：** 大道至简的最高形态，不是规则更少——而是因为正确抽象已经存在，那些不必要的规则根本不需要再写。
