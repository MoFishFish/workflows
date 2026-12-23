# workflows

MoFishFish 名下各仓库共用的 composite actions 与可复用 workflow。

> 私有仓库之间引用，**两边**都要开
> `Settings → Actions → General → Access` = “Accessible from repositories owned by the user”，
> 否则跨仓库 `uses` 直接 404。

## checkout

拉取当前仓库（`actions/checkout@v7` 的包装），默认 `fetch-depth: 0`（全部历史与 tags）。

```yaml
steps:
  - name: Checkout
    uses: MoFishFish/workflows/checkout@v1
    with:
      fetch-depth: 0   # 可选，默认 0
```

## cleanup-runs

删掉本仓库的历史运行记录，只保留当前这一次。注意它会清理**整个仓库**所有 workflow 的运行记录，
不只是当前这个 workflow。

```yaml
permissions:
  actions: write

steps:
  - name: Cleanup Runs
    if: always()
    uses: MoFishFish/workflows/cleanup-runs@v1
    env:
      GH_TOKEN: ${{ github.token }}
      GH_REPOSITORY: ${{ github.repository }}
```

## rebuild-step

把**当前分支**压成单个 `Rebuild` 提交并强制推送。step 级调用，混在已有 workflow 里用。

```yaml
permissions:
  contents: write

steps:
  - name: Checkout
    uses: MoFishFish/workflows/checkout@v1
    with:
      fetch-depth: 0

  - name: Rebuild Branch
    uses: MoFishFish/workflows/rebuild-step@v1
```

## rebuild（本仓库用）

把本仓库分支压成单个 `Rebuild` 提交，跑完清理自己的运行记录。
只用于 `MoFishFish/workflows` 自身，不再支持跨仓库操作。

```yaml
on:
  workflow_dispatch:
    inputs:
      confirm_rebuild: {type: boolean, default: false}
concurrency:
  group: workflows
  cancel-in-progress: false
steps: Guard → Checkout → Rebuild Branch → Cleanup Runs
```

## 各仓库 Rebuild 用法

| 仓库 | workflow | 做什么 | 确认输入 |
|---|---|---|---|
| `1` | `rebuild.yml` | 压分支 | `confirm_rebuild` |
| `cf` | `pipeline.yml` | 压分支 → 构建 Windows exe → 发 `latest` release | `confirm_rebuild` |
| `cf-proxy` | `pipeline.yml` | 删 Worker → 压分支 → 部署 → 补 Route | `confirm_rebuild` |
| `cad-preview` | `pipeline.yml` | 压分支 → 部署 Pages | `confirm_rebuild` |
| `workflows` | `rebuild.yml` | 压分支 | `confirm_rebuild` |

统一的确认文案：`确认压掉全部提交历史（不可撤销）`。

## 并发约定

| 仓库 | 被动构建 workflow | group | cancel |
|---|---|---|---|
| `cf` | `build.yml`（push） | `cf` | true |
| `cf` | `pipeline.yml`（手动） | `cf` | false |
| `cf-proxy` | `deploy.yml`（push） | `cf-proxy` | true |
| `cf-proxy` | `pipeline.yml`（手动） | `cf-proxy` | false |
| `cad-preview` | `deploy.yml`（push） | `cad-preview` | true |
| `cad-preview` | `pipeline.yml`（手动） | `cad-preview` | false |
| `1` | `rebuild.yml`（手动） | `1` | false |
| `workflows` | `rebuild.yml`（手动） | `workflows` | false |

同一个 group 内：连续 push 会取消旧的构建；手动 rebuild 排队，不被取消。
