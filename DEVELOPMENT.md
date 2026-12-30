# 开发指南

按 [README 中的环境要求](README.md#本地运行)准备工具。以下命令运行受控的执行器测试，无需编译 Rust，也不会发布内容：

```bash
python3 -m unittest discover -s tests -v
```

Windows 上如果 Bash 不在 `PATH` 中，将 `BASH` 设为 Git Bash 可执行文件路径。测试使用模拟 cargo 结果，实际运行执行器和报告生成器，覆盖基准测试失败、日志写入、测量缺失、报告生成失败和过时缓存结果等情况。

使用已提交的依赖图编译全部基准测试：

```bash
cargo bench --workspace --locked --no-run
```

[完整运行脚本](run_benchmarks.sh)将 Cargo 目标目录固定为仓库的 `target/`，即使设置了 `CARGO_TARGET_DIR`。每次运行前清除 `target/criterion/`、`results/` 和 `report.html`，以便保留编译缓存并重新测量。执行器会尝试所有库。任意基准测试或日志写入失败都会阻止报告生成，并使脚本返回非零状态。

## 依赖兼容性

`merman-render 0.8.0-alpha.3` 需要匹配的 `dugong`、`dugong-graphlib` 和 `manatee 0.8.0-alpha.3` API。Cargo 的预发布版本范围允许解析到 alpha.6，而该版本移除了渲染器使用的 API。在 `Cargo.lock` 中保持这些版本兼容，升级时使用上面的编译命令并执行一次完整运行。参见 [issue #7](https://github.com/storytellerF/mermaid-rust-benchmark/issues/7)。执行器使用 `--locked`，因此普通基准测试不能修改依赖图。升级时，让 `crates.json` 和 `README.md` 显示的库版本与锁文件保持一致。

## CI 与部署

[发布工作流](.github/workflows/deploy-pages.yml)支持手动触发，也会在推送到 `main` 且改动命中路径过滤器时运行。仅修改 README、开发指南或 `tests/**`不会触发该工作流。[验证工作流](.github/workflows/verify-pr.yml)和 Pages 共用[基准构建](.github/workflows/benchmark.yml)。面向 `main` 的 PR 和每次 `main` 推送都通过验证工作流执行受控测试和 `cargo bench --workspace --locked --no-run`，不采集测量结果或部署站点。仅 main 推送保存缓存，PR 和手动运行只读恢复。Pages 工作流先运行受控测试，再执行完整基准测试。两步都成功后，才将 `report.html` 作为站点的 `index.html` 上传到 Pages。部署作业依赖基准测试作业成功。不要为这些步骤添加 `continue-on-error`，也不要给部署作业添加 `always()`。

## 报告主题检查

独立 HTML 报告自动跟随 `prefers-color-scheme`，支持运行中切换及页面返回。图表系列保留语义颜色。

可选的浏览器测试需要 Python Playwright 和已安装的 Google Chrome：

```bash
python3 -m venv .venv
.venv/bin/pip install playwright
.venv/bin/python tests/test_report_theme.py -v
```

Windows 上改用 `.venv/Scripts/python` 和 `.venv/Scripts/pip`。测试从报告所用的 CDN 加载 Chart.js，因此需要网络访问。覆盖首次加载浅色/深色偏好、刷新、运行中切换、实际文字对比度、链接交互状态，以及 Chart.js 加载失败时的可读提示。未安装 Playwright 时，标准 unittest 测试会跳过这些可选检查。报告测试数据为合成测量值，不代表实际基准性能。
