# z-link-net 架构诊断分析

> 分析对象为当前工作树（含未提交改动）。Archify Code Analysis 一次只运行一个语言适配器；本仓库核心为 Zig，当前 Archify 适配器不支持 Zig，因此核心代码未纳入分析。

## 报告入口

| 语言 | 范围 | 纳入文件 | 发现 | 入口 |
| --- | --- | ---: | --- | --- |
| Python | 全仓 Python 脚本 / 工具（含 zlchaos） | 87 | 74（0 error / 28 warning / 46 info） | [Python 报告](analysis/repo.analysis.html) |
| TS / JS | 全仓 TS / JS（zlbench WebUI、Node SDK 绑定） | 28 | 16（0 error / 5 warning / 11 info） | [TS/JS 报告](../code-analysis-ts/analysis/repo.analysis.html) |
| Go | `zlstack-sdk/bindings/go` | 7 | 6（0 error / 2 warning / 4 info） | [Go 报告](../code-analysis-go/analysis/repo.analysis.html) |
| Rust | `zlstack-sdk/bindings/rust` | 2 | 0 | [Rust 报告](../code-analysis-rust/analysis/repo.analysis.html) |

## 架构图对齐

Python 与 TS/JS 报告已通过 `overlay-map.json` 映射到总览架构图组件，`offDiagram` 为 0：

- Python：`overlay-map.json`（本目录）
- TS/JS：`../code-analysis-ts/overlay-map.json`

Go / Rust 报告是独立工作台（未带 `--ir`），因为绑定目录不在总览图组件路径内。

## 覆盖缺口

- Zig：1117 个 `.zig` 文件，Archify Code Analysis 无 Zig 适配器，未分析。
- C / C++：缺少 `compile_commands.json`，未分析。
- 以上结果只能代表对应语言的脚本、工具与绑定代码，不能代表 zlink / zlcore / zlstackd / zlwebserver 等 Zig 核心的健康度。

## 重跑

```sh
# Python（带架构图映射）
node /root/.agents/skills/archify/bin/archify.mjs code-analysis prepare /root/work1/z-link-net \
  --out /root/work1/z-link-net/zldoc/docs/archify/code-analysis \
  --locale zh-CN --language py \
  --ir /root/work1/z-link-net/zldoc/docs/archify/zlink-net-overview.json \
  --map /root/work1/z-link-net/zldoc/docs/archify/code-analysis/overlay-map.json \
  --quality showcase

# TS/JS
node /root/.agents/skills/archify/bin/archify.mjs code-analysis prepare /root/work1/z-link-net \
  --out /root/work1/z-link-net/zldoc/docs/archify/code-analysis-ts \
  --locale zh-CN --language ts \
  --ir /root/work1/z-link-net/zldoc/docs/archify/zlink-net-overview.json \
  --map /root/work1/z-link-net/zldoc/docs/archify/code-analysis-ts/overlay-map.json \
  --quality showcase

# Go / Rust（独立工作台）
node /root/.agents/skills/archify/bin/archify.mjs code-analysis prepare /root/work1/z-link-net/zlstack-sdk/bindings/go \
  --out /root/work1/z-link-net/zldoc/docs/archify/code-analysis-go \
  --locale zh-CN --language go --quality showcase

node /root/.agents/skills/archify/bin/archify.mjs code-analysis prepare /root/work1/z-link-net/zlstack-sdk/bindings/rust \
  --out /root/work1/z-link-net/zldoc/docs/archify/code-analysis-rust \
  --locale zh-CN --language rust --quality showcase
```
