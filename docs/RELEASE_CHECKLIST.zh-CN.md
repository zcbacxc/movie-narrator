[![English](https://img.shields.io/badge/English-Release_Checklist-blue)](RELEASE_CHECKLIST.md)
[![简体中文](https://img.shields.io/badge/简体中文-发布清单-green)](RELEASE_CHECKLIST.zh-CN.md)

# v1.8.0 发布清单

> **v1.8.0 版本的完成定义（Definition of Done）。** 在创建 v1.8.0 标签
> 并发布到 PyPI 之前，必须逐项核实并勾选本清单中的所有项目。
> 项目按类别分组；每项均附有验证命令或方法。

---

## 发布硬门禁

- [ ] **待打标签的提交 CI 全绿**
  - 命令：`gh run list --workflow=ci.yml --branch main --limit 1`
  - 预期结果：即将打标签的提交为 `completed` / `success`
  - 说明：`publish.yml` 会重新核对 `test` 检查，缺失、运行中或失败都会中止发布

- [ ] **标签符合语义化版本**
  - 格式：`vMAJOR.MINOR.PATCH`，可选 `-prerelease`（如 `v1.8.0`、`v1.8.0-test`）
  - 拒绝：`1.8.0`（缺 `v`）、`v1.8`（缺 patch）、`v1.8.0.1`（四段）、`v1.8.0-`（空预发布）
  - 说明：`publish.yml` 在构建前校验标签

- [ ] **存在对应标签的 CHANGELOG 段**
  - 验证：`CHANGELOG.md` 中存在带日期的 `## [1.8.0]` 标题
  - 预期结果：段存在；缺失时 `publish.yml` 直接失败，不再生成占位说明

- [ ] **wheel 可用原生 pip 安装**
  - 命令（Linux/macOS）：`python -m build && python -m venv .ic && .ic/bin/pip install dist/*.whl`
  - 命令（Windows）：`python -m build && python -m venv .ic && .ic\Scripts\pip install dist\*.whl`
  - 预期结果：依赖解析成功，`python -c "import movie_narrator, PIL"` 正常
  - 说明：先构建——执行 `python -m build` 之前没有 `dist/`。CI 通过 `uv --overrides` 安装，PyPI 用户用的是原生 pip，因此本项才是可安装性的权威检查

---

## 代码质量

- [ ] **mypy：零错误**
  - 命令：`mypy src/movie_narrator`
  - 预期结果：`Success: no issues found in ... source files`
  - 说明：必须在 `pyproject.toml` 配置的 Python 3.11 目标下通过；必须与 CI 的 `mypy` 调用完全一致

- [ ] **ruff：零错误**
  - 命令：`ruff check src/`
  - 预期结果：无输出（退出码 0）
  - 说明：所有 `E`、`F`、`W`、`BLE`、`A` 规则必须通过（详见 `pyproject.toml`）；CI 仅检查 `src/`

> **代码格式化（非阻塞）**：`ruff format` 未通过 CI 或 pre-commit 强制（未配置 `.pre-commit-config.yaml`）。作为独立 `chore/ruff-format` 清理项跟踪，使 diff 与发布改动隔离。

- [ ] **测试覆盖率达标**
  - 命令：`pytest --cov=movie_narrator --cov-report=term-missing --cov-fail-under=90`
  - 预期结果：`Required test coverage of 90% reached. Total coverage: XX%`
  - 说明：阈值由 `.coveragerc` + `ci.yml` 定义；不得回退

---

## 测试

- [ ] **单元测试：全部通过**
  - 命令：`pytest -v -m "not integration"`
  - 预期结果：`XX passed`（0 失败，0 错误）

- [ ] **集成测试：全部通过**
  - 命令：`pytest -v -m integration`
  - 预期结果：全部通过（本地缺少 scenedetect/ffmpeg 时可能跳过；CI 会装齐后运行）

- [ ] **E2E 冒烟测试通过**
  - 命令：`pytest -v tests/test_e2e_smoke.py`
  - 预期结果：无错误通过

- [ ] **契约测试通过**
  - 命令：`pytest -v tests/test_contract.py`
  - 预期结果：重新导出、协议与 `CONTRACT_VERSION` 测试通过

---

## 安全

- [ ] **SAST (bandit) 通过，零高置信度发现**
  - 命令：`bandit -r src/movie_narrator -c pyproject.toml`
  - 预期结果：无问题，或仅有带文档化例外的低/中级别

- [ ] **依赖审计（pip-audit）与 CI 策略一致**
  - 命令：`pip-audit`
  - 预期结果：CI 实际安装的环境中 `No known vulnerabilities found`
  - 说明：任何保留的 `--ignore-vuln` 都必须在 `ci.yml` 中写明理由；发布 PR 中清理过期忽略项

- [ ] **代码中无硬编码密钥**
  - 方法：人工审查 + GitHub secret scanning
  - 预期结果：没有凭据被提交

- [ ] **ADR-011 禁区依赖检查通过**
  - 命令：`python scripts/check_forbidden_deps.py`
  - 预期结果：未发现禁区 pip 可安装包

- [ ] **FFmpeg 捆绑检查通过**
  - 命令：`python scripts/check_no_ffmpeg_bundle.py`
  - 预期结果：wheel 中无 `ffmpeg` / `ffprobe` 二进制；`publish.yml` 也会运行

---

## 文档

- [ ] **CHANGELOG.md 已定稿**
  - 验证：审阅 `CHANGELOG.md`
  - 预期结果：
    - 新增带日期的 `## [1.8.0]` 标题（原为 `[Unreleased]`）
    - `CONTRACT_VERSION` 行使用规范格式：``- `CONTRACT_VERSION` remains (1, 4, 0). All NNN tests pass (N skipped in CI, 0 failures). +M new tests vs v1.7.0.``
    - 底部版本比较链接已更新（`[Unreleased]` → `.../compare/v1.8.0...HEAD`，新增 `[1.8.0]` 链接）
    - 历史条目保持不变

- [ ] **ROADMAP 反映 v1.8.0**
  - 验证：`docs/ROADMAP.zh-CN.md`（及 `.md`）
  - 预期结果：v1.8.0 行**随发布提交**加入已完成表——在该提交之前不要求已存在

- [ ] **当前版本对齐**
  - 方法：扫描**所有**公开文档（`docs/**/*.md` + `README.md`），查找上个版本 `v1.7.0` 作为"当前版本"的声明——不要依赖固定文件清单
  - 预期结果：所有过期戳更新为 **v1.8.0**；合理的历史引用保留；重跑扫描直到只剩合法引用
  - 说明：同时更新本地 `CLAUDE.md` 的"当前版本"行（gitignored）

- [ ] **mkdocs 构建成功**
  - 命令：`mkdocs build`
  - 预期结果：构建完成；已知 `--strict` 警告（跨树 `../` 链接、griffe 文档串提示）按 `.claude/rules/documentation.md` 属预期项

---

## 发布准备

- [ ] **版本号已对齐**
  - 验证：
    - `pyproject.toml` → `version = "1.8.0"`
    - `src/movie_narrator/contract.py` → `CONTRACT_VERSION` 仅在 API 变化时递增（否则保持 `(1, 4, 0)`）
    - `docs/ROADMAP.zh-CN.md` → 显示相同的 `CONTRACT_VERSION`
    - `docs/MIGRATION.zh-CN.md` → 当前版本注记已更新
  - 预期结果：包版本 1.8.0；契约版本与 API 面一致

- [ ] **标签命名遵循语义化版本**
  - 格式：`v1.8.0`（小写 `v`、`MAJOR.MINOR.PATCH`、不带构建元数据）
  - 命令：`git tag -a v1.8.0 -m "v1.8.0 — <主题>"`
  - 说明：使用注解标签；标签推送必须与分支推送分开

- [ ] **打标签前先过 CI 门禁**
  - 命令：`gh run list --workflow=ci.yml --branch main --limit 1`
  - 预期结果：`main` 最新一次运行为 `completed` / `success`
  - 说明：CI 运行中或失败时绝不打标签——`publish.yml` 也会拒绝

- [ ] **PyPI 发布工作流就绪**
  - 验证：`.github/workflows/publish.yml` 会校验 SemVer 标签、提交的 `test` 检查、CHANGELOG 段以及原生 `pip` 安装
  - 手动验证：
    ```bash
    python -m venv /tmp/ic
    /tmp/ic/bin/pip install dist/movie_narrator-1.8.0-py3-none-any.whl
    /tmp/ic/bin/mn version  # 应显示 1.8.0
    ```

- [ ] **GitHub Release 遵循 release.md 规范**
  - 标题：`v1.8.0 — <主题>`
  - 正文：逐字复制 `CHANGELOG.md` 的 `## [1.8.0]` 章节，并附完整 CHANGELOG 链接
  - 每个标签只允许一个**非草稿** Release

- [ ] **Git 标签已推送**
  - 命令：`git push origin v1.8.0`
  - 预期结果：标签出现在 GitHub，发布工作流启动，`movie-narrator==1.8.0` 发布

---

## 发布后

- [ ] **PyPI 发布已验证**
  - 验证：
    ```bash
    pip install movie-narrator==1.8.0
    python -c "from movie_narrator.contract import CONTRACT_VERSION; print(CONTRACT_VERSION)"
    ```
  - 预期结果：原生 pip 干净安装，导入正常，版本 1.8.0

- [ ] **维护分支（按约定不创建）**
  - 验证：不适用——回溯修复按项目惯例落在 `main`

---

*请在发布候选（RC）阶段使用本清单。通过所有项的最终 RC
即成为 v1.8.0 正式版。*
