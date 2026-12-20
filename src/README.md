# 源代码目录（三个版本快照）

本目录按课程实践提交要求收录 WordCraft 的三个版本源代码快照。每个子目录都是对应 master 提交的完整源码树（由 `git archive` 自对应标签导出，仅排除 `src/` 自身以免递归；含 `crates/`、`apps/`、`xtask/`、`contributors/`、`assets/`、`docs/`、`packaging/`、`.github/`、`.cargo/`、`Cargo.toml`、`Cargo.lock`、`AGENTS.md`、`README.md`、`ROADMAP.md`、许可证与 `ATTRIBUTION.md` 等；标注版与维护版另含 `note/`），与标签内容逐文件一致。

| 目录 | 版本 | master 提交 | 标签 | 文件数 | 说明 |
|---|---|---|---|---:|---|
| `原始代码/` | v0.5.0（上游原样） | `1d4f741` | `initial` | 356 | fork 时的原始代码，未做改动 |
| `标注后代码/` | v0.5.0-annotated | `9a48986` | `annotated` | 359 | `crates/layout` 8 个产品源文件 +2,047 行中文标注，含 `note/` 泛读与精读笔记 |
| `维护后代码/` | v0.7.0 | `master` 第三版 | `v0.7.0` | 383 | 新增 Writing Insights 子系统（v0.6.0 + v0.7.0 二次增强）与上游缺陷修复，含 `note/` 报告 |

## 复核方法

```sh
# 各目录文件数与上表一致（依次 356 / 359 / 383；目录项不计）
find src/原始代码 src/标注后代码 src/维护后代码 -type f | wc -l

# 与对应标签逐文件比对：无输出即完全一致
rm -rf /tmp/chk-initial && mkdir -p /tmp/chk-initial
git archive initial -- . ':(exclude)src' | tar -x -C /tmp/chk-initial
diff -r /tmp/chk-initial src/原始代码

rm -rf /tmp/chk-annotated && mkdir -p /tmp/chk-annotated
git archive annotated -- . ':(exclude)src' | tar -x -C /tmp/chk-annotated
diff -r /tmp/chk-annotated src/标注后代码

rm -rf /tmp/chk-v070 && mkdir -p /tmp/chk-v070
git archive v0.7.0 -- . ':(exclude)src' | tar -x -C /tmp/chk-v070
diff -r /tmp/chk-v070 src/维护后代码
```

说明：`src/维护后代码/` 是标签 `v0.7.0` 的完整树（不含根目录 `src/` 自身）；仓库根目录本身保持 Rust workspace 布局（`crates/*/src/`、`apps/*/src/`），对应维护后代码。`src/` 下三个快照用于按版本直接查阅三套源代码。
