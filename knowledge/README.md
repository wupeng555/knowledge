# PUBGM 知识库

`knowledge/` 是本项目业务知识的**唯一事实源**。`.env` 里的两段上下文是它的**编译产物**，
由脚本生成，不要手改。

## 注入分三层

| 层 | 内容 | 注入点 | 时机 |
|---|---|---|---|
| **常驻集** | `index.json` → `compose.global`（当前 6 个文件） | `.env` 的 `PUBGM_AI_CONTEXT` → `aiContexts.aiAct` | 每次 `aiAct` 调用 |
| **步骤级** | 单个知识文件 | `.env` 的 `PUBGM_KB_<SLUG>`，在 YAML 里用 `${{PUBGM_KB_XXX}}` 引用 | 只作用于该步骤的 prompt |
| **生成期** | 全部知识 | 生成用例时把相关片段写进提示词 | 只影响产出的 YAML 细节 |

> 为什么这样分：业务知识会持续增长。**常驻集保持小而稳定**（目标 ≤800 字），
> 长尾知识放到"步骤级引用"和"生成期参考"，避免每次 `aiAct` 都背上几千字导致注意力分散、成本上升。
> 当前常驻集仍是 6 个文件，是为了与拆分前**逐字一致**；稳定后再收缩到 `app.md + flows/tutorial.md`（见 `compose.target_global_phase2`），切换前必须做 A/B 验证。

## 日常操作（唯一正确顺序）

```bash
# 1. 改知识：只改 knowledge/**，不要改 .env
# 2. 编译进 .env（会自动备份、回读校验）
python tools/build_knowledge_env.py
# 3. 校验结构与同步状态
python tools/validate_knowledge.py --check-env
# 4. 同步镜像 + 供资料库上传
python tools/sync_knowledge.py
```

反向（手改 `.env` 想当事实源）是不允许的：`validate_knowledge.py --check-env` 会报漂移。

## 条目约定

- 每个 `.md` 带 front-matter：`id / type / title / applies_to / tags / evidence / confidence / owner`；
- `evidence` 必须能追溯（runId 或截图路径），没有证据的条目不要合入；
- `confidence: low` 的条目先放 `candidates/`，不参与注入；
- 与既有条目冲突时写进 `conflicts.md`，不自动覆盖（全量注入下，一条错知识会影响所有用例）。

## 步骤级引用怎么写

```yaml
cases:
  - name: Discord渠道登出
    steps:
      - aiAct:
          prompt: ${{PUBGM_KB_FLOWS_LOGOUT}}   # 只有这一条会带上完整登出状态机
```

生成用例时，`view-to-yaml` 会根据 `.md` 的 `knowledge:` 声明自动写入这类引用。
