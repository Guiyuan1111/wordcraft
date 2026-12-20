# 源代码目录（三个版本快照）

本目录按课程实践提交要求收录 WordCraft 的三个版本源代码快照。每个子目录都是对应 master 提交的完整工作区源码（含 `crates/`、`apps/`、`xtask/`、`contributors/`、`assets/`、`.cargo/`、`Cargo.toml`、`Cargo.lock`、许可证与 `ATTRIBUTION.md` 等，含构建所需的字体、图标、连字符词典资源），由 `git archive` 自对应标签导出，与标签内容逐文件一致。

| 目录 | 版本 | master 提交 | 标签 | 说明 |
|---|---|---|---|---|
| `原始代码/` | v0.5.0（上游原样） | `1d4f741` | `initial` | fork 时的原始代码，未做改动（288 个文件） |
| `标注后代码/` | v0.5.0-annotated | `9a48986` | `annotated` | `crates/layout` 全模块 +2,047 行中文标注（288 个文件） |
| `维护后代码/` | v0.7.0 | `master` 第三版 | `v0.7.0` | 新增 Writing Insights 子系统（v0.6.0 + v0.7.0 二次增强）与上游缺陷修复（296 个文件） |

## 复核方法

```sh
# 各目录文件数与上表一致（依次 288 / 288 / 296）
find src/原始代码 src/标注后代码 src/维护后代码 -type f | wc -l

# 与对应标签逐文件比对：无输出即完全一致
git archive initial   crates apps xtask contributors assets .cargo Cargo.toml Cargo.lock rustfmt.toml clippy.toml LICENSE-MIT LICENSE-APACHE NOTICE ATTRIBUTION.md README.md | tar -x -C /tmp/chk-initial
diff -r /tmp/chk-initial src/原始代码
```

仓库根目录本身仍是 Rust workspace 布局（`crates/*/src/`、`apps/*/src/`），对应维护后代码；`src/` 下的三个快照用于按版本直接查阅三套源代码。
