# PUBGM 知识库

`knowledge/` 是本项目业务知识的**唯一事实源**。`.env` 里的知识变量是它的**编译产物**，由脚本生成，不要手改。

**单一源约定（2026-12-08 定）**：本目录（`C:/Users/PENG.WU/Desktop/PUBG/knowledge`）是唯一事实源；
`F:/AIWork/SKILL/auto/knowledge_repo/knowledge` 是指向这里的 **NTFS 目录联接（junction）**，
技能与 GitHub 知识仓库通过它读同一份文件。不要绕过联接直接改 F 盘那份。

## 注入链路

```
knowledge/**（8 条正式知识）
   ↓ build_knowledge_env.py（发布时编译）
.env 的 PUBGM_AI_CONTEXT + 9 个 PUBGM_KB_* 键
   ↓ run_midscene.py 的 load_env()（执行时读取）
midscene.config.mjs → aiContexts.aiAct
```

| 层 | 内容 | 注入点 | 时机 |
|---|---|---|---|
| **常驻集** | `index.json` → `compose.global`（**7 个文件 / 2035 字**） | `.env` 的 `PUBGM_AI_CONTEXT` → `aiContexts.aiAct` | 每次 `aiAct` 调用 |
| **步骤级** | `flows/logout.md`（1392 字） | `${{PUBGM_KB_FLOWS_LOGOUT}}` | 只有引用它的那一步 |
| **生成期** | 全部知识 | `view-to-yaml` 读 `knowledge_repo/knowledge/**` | 只影响产出的 YAML 细节 |

> 常驻集不是越短越好。A/B 实测：收缩到 391 字时 QQ 用例失败，全量 1127 字时 4/4 通过。
> 当前 7 个文件是**全量保留**的结果；第 8 条 `flows/logout.md` 是登出专用，天生属于步骤级，不是为省钱砍的。

**汇总文件 `knowledge_publish/PUBGM_业务知识库汇总.md` 不参与注入**——它是 4399 字的完整可读快照
（正文 3429 + 元信息约 960），给人看、随 git 提交。手改它不改变用例行为，且下次发布会被覆盖。

WorkBuddy 资料库链路已废弃（2026-12-08）：不上传，旧文档要手动删。

## 日常操作（唯一正确顺序）

```bash
# 1. 改知识：只改 knowledge/**，不要改 .env
# 2. 编译进 .env（会自动备份、回读校验）
py -3 tools/build_knowledge_env.py
# 3. 校验结构与同步状态
py -3 tools/validate_knowledge.py --check-env
# 4. 生成汇总快照（只写 PUBG 仓库内 knowledge_publish/）
py -3 tools/knowledge_publish.py
# 5. PUBG 项目留档 + 同步到知识仓库并推送（命令见 HANDOFF_2026-12-08.md §10）
git add -A && git commit -m "knowledge: ..."
```

反向（手改 `.env` 想当事实源）不允许：`validate_knowledge.py --check-env` 会报漂移。

## 条目约定

- 每个 `.md` 带 front-matter：`id / type / title / applies_to / tags / evidence / confidence / owner / last_verified`
- `evidence` 必须能追溯（runId 或截图路径），没有证据的条目不要合入
- 正式知识必须有 `last_verified`（YYYY-MM-DD）；超 90 天未复验会给 WARN
- `confidence: low` 的条目先放 `candidates/`，不参与注入
- 前提被证伪的候选移到 `candidates/rejected/` 并写驳回依据，**不要重新合并**
- 与既有条目冲突时写进 `conflicts.md`，不自动覆盖（全量注入下，一条错知识会影响所有用例）
- 环境快照（如"设备已装 8 款 App"）不要写进常驻知识，要写成条件式规则

## 步骤级引用怎么写

```yaml
cases:
  - name: Discord渠道登出
    steps:
      - aiAct:
          prompt: ${{PUBGM_KB_FLOWS_LOGOUT}}   # 只有这一步带完整登出状态机
```

生成用例时，`view-to-yaml` 会先读 `knowledge_repo/knowledge/**` 的相关条目，再决定步骤怎么写。
